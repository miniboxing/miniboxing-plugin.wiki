The miniboxing plugin has been conveniently installed and configured in the Miniboxing virtual machine. The only step necessary to launch a terminal which allows access to `mb-scalac` and `mb-scala` which are the equivalents of `scalac` and `scala` with the miniboxing plugin included.

To start, fire up `Terminal (with mb-scala / mb-scalac)` from the `Miniboxing` directory on the desktop. You should be able to fire up all of `scalac` (the scala compiler) and `scala` (the scala interpreter and executor) and their miniboxing-enabled counterparts:
```bash
acc@acc-vm:~$ scala # same for mb-scala, you won't notice the difference
Welcome to Scala version 2.10.0 (OpenJDK Client VM, Java 1.7.0_09).
Type in expressions to have them evaluated.
Type :help for more information.

scala> 
acc@acc-vm:~$ scalac # same for mb-scala, you won't notice the difference
Usage: scalac <options> <source files>
...
```

Before we start, please update the project, as there's always something we overlooked or could be improved:
```bash
acc@acc-vm:~$ cd Workspace/miniboxing-plugin/
acc@acc-vm:~/Workspace/miniboxing-plugin$ git pull origin wip
...
acc@acc-vm:~/Workspace/miniboxing-plugin$ sbt clean compile package
...
```


Now, let us create a small program to use miniboxing on:
```bash
acc@acc-vm:~$ cd ~/Workspace
acc@acc-vm:~/Workspace$ mkdir -p Sandbox
acc@acc-vm:~/Workspace$ cd Sandbox
acc@acc-vm:~/Workspace/Sandbox$ 
```

Now use your favorite editor to imput the followning code in a file named `C.scala`:
```scala
import miniboxing.plugin.minispec // import the miniboxing annotation

class C[@minispec T](val t: T)
```

After you saved the file, return to the prompt and type:
```scala
$ mb-scalac C.scala 
Specializing class C...

  // interface:
  abstract trait C[T] extends AnyRef {
    def $init$(): Unit                                                    
    val t: T                                                              
    val t_J(val T_TypeTag: Byte): Long                                    
  }

  // specialized class:
  class C_J[Tsp] extends C[Tsp] {
    def <init>(val T_TypeTag: Byte)(t: Long): C_J[Tsp]                     // is a specialized implementation of constructor C
    private[this] val T_TypeTag: Byte                                      // no info
    private[this] val t: Long                                              // is a specialized implementation of value t
    val t: Tsp                                                             // is a forwarder to value t_J
    val t_J(val T_TypeTag: Byte): Long                                     // is a setter or getter for value t
  }

  // specialized class:
  class C_L[Tsp] extends C[Tsp] {
    def <init>()(t: Tsp): C_L[Tsp]                                         // is a specialized implementation of constructor C
    private[this] val t: Tsp                                               // is a specialized implementation of value t
    val t: Tsp                                                             // is a setter or getter for value t
    val t_J(val T_TypeTag: Byte): Long                                     // is a forwarder to value t
  }
```

Here we see the interface `C[T]`, which is the top class and its two miniboxed variants, `C_J` for primitive types and `C_L` for reference types. One can easily spot a difference between the two: in `C_J` there are two fields, `t` of type `Long` and `T_TypeTag` of type Byte. These correspond to the miniboxed value. On the other hand, `C_L` only contains a reference of type `Tsp`. In the attached comments, we can see exactly what each member is supposed to do. This comes from the way the specialization (and miniboxing) transformations work: they first record the metadata for the transformation and only later they perform the actual tree rewriting. But making sense of this metadata can be tricky: in each class we have two members called t. To overcome this, we can use the `-uniqid` option:

```scala
mb-scalac C.scala -uniqid
Specializing class C#7182...

  // interface:
  abstract trait C#7182[T#7183] extends AnyRef#2277 {
    def $init$#17595(): Unit#616                                          
    val t#8328: T#7183                                                    
    val t_J#17118(val T_TypeTag#17119: Byte#1219): Long#643               
  }

  // specialized class:
  class C_J#17120[Tsp#17121] extends C#7182[Tsp#17121] {
    def <init>#17123(val T_TypeTag#17127: Byte#1219)(t#17126: Long#643): C_J#17120[Tsp#17121] // is a specialized implementation of constructor C#8330
    private[this] val T_TypeTag#17122: Byte#1219                           // no info
    private[this] val t#17130: Long#643                                    // is a specialized implementation of value t#8329
    val t#17131: Tsp#17121                                                 // is a forwarder to value t_J#17128
    val t_J#17128(val T_TypeTag#17129: Byte#1219): Long#643                // is a setter or getter for value t#17130
  }

  // specialized class:
  class C_L#17586[Tsp#17587] extends C#7182[Tsp#17587] {
    def <init>#17588()(t#17590: Tsp#17587): C_L#17586[Tsp#17587]           // is a specialized implementation of constructor C#8330
    private[this] val t#17593: Tsp#17587                                   // is a specialized implementation of value t#8329
    val t#17594: Tsp#17587                                                 // is a setter or getter for value t#17593
    val t_J#17591(val T_TypeTag#17592: Byte#1219): Long#643                // is a forwarder to value t#17594
  }
```

With `-uniqid`, references became more explicit: each symbol in the compiler receives an unique id and it is displayed after its name. Now we can see exactly which name refers to which symbol. So far, we have the two classes and we can see both define `t` and `t_J`. In the primitive type class `C_J`, `def t_J` is a getter for the miniboxed value and `def t` is a forwarder which boxes. In the other class, `C_L` we have `def t` as a getter while `def t_J` does unboxing. We will see this pattern recurring many times in the transformation.

So far we've seen the metadata, which miniboxing kindly displays for us. But we might also want to see the intermediate representation, which is build based on the metadata. To do so, we use `-Xprint:minibox`:

```scala
mb-scalac C.scala -Xprint:minibox
Specializing class C#7182...
...
[[syntax trees at end of                   minibox]] // C.scala
package <empty> {
  abstract trait C[@miniboxing.plugin.minispec T >: Nothing <: Any] extends scala.AnyRef {
    def /*C*/$init$(): Unit = {
      ()
    };
    <stable> <accessor> <paramaccessor> def t: T;
    <stable> <accessor> <paramaccessor> def t_J(T_TypeTag: Byte): Long
  };
  class C_J[Tsp >: Nothing <: Any] extends AnyRef with C[Tsp] {
    <synthetic> <paramaccessor> private[this] val T_TypeTag: Byte = _;
    def <init>(T_TypeTag: Byte)(t: Long): C_J[Tsp] = {
      C_J.super.<init>();
      ()
    };
    <stable> <accessor> <paramaccessor> def t_J(T_TypeTag: Byte): Long = C_J.this.t;
    <paramaccessor> private[this] val t: Long = _;
    <stable> <accessor> <paramaccessor> def t: Tsp = MiniboxConversions.this.minibox2box[Tsp](C_J.this.t_J(C_J.this.T_TypeTag), C_J.this.T_TypeTag)
  };
  class C_L[Tsp >: Nothing <: Any] extends AnyRef with C[Tsp] {
    def <init>()(t: Tsp): C_L[Tsp] = {
      C_L.super.<init>();
      ()
    };
    <stable> <accessor> <paramaccessor> def t_J(T_TypeTag: Byte): Long = MiniboxConversions.this.box2minibox_tt[Tsp](C_L.this.t, T_TypeTag);
    <paramaccessor> private[this] val t: Tsp = _;
    <stable> <accessor> <paramaccessor> def t: Tsp = C_L.this.t
  }
}
```

You probably noticed the calls to `MiniboxConversions.this.box2minibox` and its reverse, `MiniboxConversions.this.minibox2box`. Thses convert from one representation to the other. The compiler flags you may be interested in are:
```
  -Xshow-phases               show the compiler phases (notice how mb-scalac includes minibox while scalac does not)
  -Xprint:<phase>             print trees at the end of <phase>
  -uniqid                     prepend symbol id to the symbol name, to distinguish between symbols
  -J-Dminiboxing.stats=true   show miniboxing rewritings
  -J-Dminiboxing.debug=true   show miniboxing debugging messages, lots of random messages shown (unless you're a plugin developer, you probably dont care)
```

Finally, let's run a program that is transformed using miniboxing:
```scala
  import miniboxing.plugin.minispec

  class MBme[@minispec U, @minispec V] {
    def clazz = this.getClass.toString
  }
  
  object Test {
    def main(args: Array[String]): Unit = {
      println(new MBme[Int, Int].clazz)
      println(new MBme[Int, String].clazz)
      println(new MBme[String, Int].clazz)
      println(new MBme[String, String].clazz)
    }
  }
```
Compile the file with:
```
  mb-scalac MBme.scala
```
And run the Test class with:
```
  mb-scala Test
```
Expected output:
```
class MBme_JJ
class MBme_JL
class MBme_LJ
class MBme_LL
```

### Checking the Compiled Code Size, For Good
Now we can finally check the miniboxed class size. This will be done with the miniboxed class:
```
cd ~/Workspace/Sandbox
mb-scalac -optimize ../miniboxing-plugin/tests/benchmarks/src/miniboxing/benchmarks/minibox/MBResizableArray.scala 
find ./miniboxing/benchmarks/minibox/MBResizableArray* -name "*.class" -ls | awk '{total += $7} END {print total}'
mb-scalac -optimize ../miniboxing-plugin/tests/benchmarks/src/miniboxing/benchmarks/minibox/MBList.scala 
find ./miniboxing/benchmarks/minibox/MBList* -name "*.class" -ls | awk '{total += $7} END {print total}'
```
In our case, these reported 19382 bytes for MBResizableArray and 10900 for MBList, which are slightly better than the sizes reported in the paper, 24.5 Kbytes for MBResizableArray and 11.5 Kbytes for MBList.
