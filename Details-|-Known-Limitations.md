#### All the known limitations have been transformed into bugs in a push to stabilize the miniboxing plugin. Therefore, please [see the github issues page](https://github.com/miniboxing/miniboxing-plugin/issues?state=open) for all the known bugs.

---

For historic reasons this is a list of known limitations as of January 2014:

 - <del>specialized fields in the constructor</del> (works in latest version) (see also [#16](https://github.com/miniboxing/miniboxing-plugin/issues/16))
```scala
     class C[@minispec T](t: T)     // use (val t: T) instead
```
 - <del>curried parameters</del> (works in latest version)
```scala
     def foo(x: X)(y: Y)(z: Z)      // use (x: X, y: Y: z: Z) instead
     class C(x: X)(y: Y)(z: Z)      // same
```
 - <del>implicit parameters</del> (works in latest version)
```scala
     class C[@minispec T: Manifest] {
       val a = new Array[T](10)
     }
     // use class C[@minispec T](mf: Manifest[T])
     // and explicitly pass the manifest where needed:
     class C[@minispec T](mf: Manifest[T]) {
       val a = mf.newArray(10)
     }     
```
NOTE: This is not an interaction with implicit values but rather with curried arguments, as in the internal representation, the first `class C` in the code above has a constructor `def <init>()(implicit evidence$1: Manifest[T])`.
 - <del>inheritance does not work yet</del> (works in latest version)
```scala
     class C[@minispec T]
     class D[@minispec T] extends [C] 
     // currently, there is no way around this limitation
```
 - <del>instantiating types with refinements</del> (works in latest version - [#21](https://github.com/miniboxing/miniboxing-plugin/issues/21))
```scala
     class C[@minispec T]
     new C { def foo = 1 } // not supported
```
 - <del>private values are not supported</del> (nice error message in latest version -- see also [#16](https://github.com/miniboxing/miniboxing-plugin/issues/16))
```scala
     class C[@minispec T] {
       private val t: T = ???       // use val t: T = ??? instead
     }
```
 - <del>the plugin does not specialize nested methods</del> (works in latest version -- see [#22](https://github.com/miniboxing/miniboxing-plugin/issues/22))
```scala
class MBL[@minispec T](val head: T, val tail: MBL[T]) {
  def contains(e: T): Boolean = {
    @annotation.tailrec def containsTail(list: MBL[T], e: T): Boolean = // nothing here gets specialized
      if (list.head == e)
        true
      else if (list.tail == null)
        false
      else
        containsTail(list.tail, e)

    containsTail(this, e)
  }
}
```
To work around this, move the inner method outside by hand.
 - <del>the plugin does not create the classloader-based instantiation code - you need to paste it by hand</del> (not intended to work automatically -- the classloader-based mechanism is too cumbersome)
 - <del>the plugin does not support the `@tailrec` annotation.</del> (works in latest version) 
The tailrec transformation will still kick in even without the annotation. Still adding `@tailred` to miniboxed code will blow up in the tail call transformation, since member duplication adds incorrect `@tailrec` annotations on members that are not actually performing tail calls, resulting in error messages from the transformation. Workaround: don't mark your tail recursive calls with `@tailrec` - they will still be tail-transformed, no worries.
 - <del>does not rewire to shortcuts:</del> (work in progress [#63](https://github.com/miniboxing/miniboxing-plugin/issues/63))
```scala
minibox2box(..., INT) => minibox2int(...)
```
TODO, it's not too hard to implement
 - <del>code in the constructor is lost:</del> (work in progress [#64](https://github.com/miniboxing/miniboxing-plugin/issues/64))
```scala
$ cat D.scala
import miniboxing.plugin.minispec

class MBme[@minispec U, @minispec V] {
  ???
}
$ mb-scalac D.scala -Xprint:minibox
...
[[syntax trees at end of                   minibox]] // D.scala
package <empty> {
  abstract trait MBme[@miniboxing.plugin.minispec U >: Nothing <: Any, @miniboxing.plugin.minispec V >: Nothing <: Any] extends scala.AnyRef {
    def /*MBme*/$init$(): Unit = {
      ()
    }
  };
  ...
  class MBme_LL[Usp >: Nothing <: Any, Vsp >: Nothing <: Any] extends AnyRef with MBme[Usp,Vsp] {
    def <init>()(): MBme_LL[Usp,Vsp] = {
      MBme_LL.super.<init>(); // no more ???
      ()
    }
  }
}
```
No workaround yet.