This tutorial will pick up where the [introduction](https://github.com/miniboxing/miniboxing-plugin/wiki/Running-|-Running-the-Plugin) left off. It will discuss the data representation aspects of the miniboxing transformation, as explained in the [Unifying Data Representation Transformations paper](https://github.com/miniboxing/miniboxing-plugin/blob/wip/docs/2014-03-ldl-draft.pdf?raw=true).

In the introduction, we created a class C:
```scala
class C[@miniboxed T](val t: T)
```
and noticed that its specialized variants `C_L` and `C_J` included a weird `Tsp @storage[Long]` type, which later boils down to `Long`. Let us look at this process.

To start, it is crucial to understand that simply transforming `Tsp` to `Long` in a specialized variant of a class is not a trivial transformation, since coercions (conversions from one representation to the other) need to be introduced correctly and optimally:
```scala
def foo[@miniboxed T](t: T): Unit = {
  println(t.toString)
}
```
Since the miniboxed version of the code, where `T` is replaced by `Long` can be used for all primitive types, including `Double`, simply printing t would not produce the double-precision floating point we expect, but its long integer encoding. This is why there is a need for a more refined translation for the miniboxed variant `foo_J`:

```scala
def foo_J(T_Tag: Byte, t: Long): Unit = {
  println(/* what should be here? */)
}
```
To test the miniboxing plugin, we need to wrap the `foo` method in an object:
```scala
object DR1 {
  def foo[@miniboxed T](t: T): Unit = {
    println(t.toString)
  }
}
```

Compiling this example with `-Xprint:minibox` will produce (the output has been simplified to improve readability):
```scala
$ mb-scalac DR1.scala -Xprint:minibox
warning: 'minibox' selects 3 phases
[[syntax trees at end of            minibox-inject]] // DR1.scala
package <empty> {
  object DR1 extends Object {
    ...
    def foo[@miniboxed T](t: T): Unit = println(t.toString());
    def foo_n_J[T](T_TypeTag: Byte, t: T @storage[Long]): Unit = println(t.toString())
  }
}

[[syntax trees at end of            minibox-coerce]] // DR1.scala
package <empty> {
  object DR1 extends Object {
    ...
    def foo[@miniboxed T](t: T): Unit = println(t.toString());
    def foo_n_J[T](T_TypeTag: Byte, t: T @storage[Long]): Unit = println(marker_minibox2box[T, Long](t).toString())
  }
}

[[syntax trees at end of            minibox-commit]] // DR1.scala
package <empty> {
  object DR1 extends Object {
    ...
    def foo[@miniboxed T](t: T): Unit = scala.this.Predef.println(t.toString());
    def foo_n_J[T](T_TypeTag: Byte, t: Long): Unit = println(MiniboxDispatch.mboxed_toString(t, T_TypeTag))
  }
}
```
It is now clear that miniboxing works in three steps:
 
 * `minibox-inject` duplicates the method and adds the `@storage[Long]` annotation to types that need to be later transformed into `Long`
 * `minibox-coerce` introduces explicit coercions such as `marker_minibox2box[T, Long]` 
 * which the `minibox-commit` phase rewrites to `MiniboxDispatch.mboxed_toString` which is an optimized `to_String` implementation.

So far, this example has shown that miniboxing is indeed structured according to the Data Representation Mechanism, into three phases, which gradually introduce and interpret conversions between different representations.

### Next Steps

You can continue with the following resources:

 * [**Benchmarking the miniboxing transformation**](https://github.com/miniboxing/miniboxing-plugin/wiki/Running-|-Macrobenchmarks)
 * [The main page of the DRT virtual machine page](https://github.com/miniboxing/miniboxing-plugin/wiki/Try-|-DRT-Demo-Virtual-Machine)