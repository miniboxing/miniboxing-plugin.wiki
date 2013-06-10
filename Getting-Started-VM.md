### VERY IMPORTANT: Installing the right version of the Scala compiler
Please follow these instructions if the virtual machine you downloaded **does not come with "v.2" or above written under "Demo VM" on the desktop wallpaper**. The problem addressed here only affects the initial version of the virtual machine.

The virtual machine distributed comes with Scala 2.10.0 which has a very nasty interaction with the latest version of the miniboxing plugin, which is compiled against Scala 2.10.3-SNAPSHOT. Normally, this should run correctly due to the backwards and forwards compatibility requirements -- but they only extend to the Scala library, not the compiler, to which the miniboxing plugin runs against. Thus, before you run, you'll need to upgrade the Scala distribution by doing the following steps:
 * Boot up the virtual machine until the desktop pops up
 * From the `Miniboxing` directory on the desktop, launch `Terminal (with mb-scalac/mb-scala)
 * Run the following commands:
```
wget http://www.scala-lang.org/downloads/distrib/files/scala-2.10.2-RC2.tgz -O scala.tgz
rm -rf /home/acc/Software/scala-2.10.0
tar xf scala.tgz 
mv scala-2.10.2-RC2/ /home/acc/Software/scala-2.10.0
rm scala.tgz
```
 * With this upgrade, the miniboxing plugin should work as expected. I apologize for the inconvenience!

***
#Getting Started
This guide will quickly explain the basic features installed in the Miniboxing VM and will provide the necessary documentation to get experiments started. To begin, there are several tasks you might be interested in doing:

 - reproducing the numbers reported in the [OOPSLA draft paper](https://github.com/miniboxing/miniboxing-plugin/blob/wip/docs/2013-03-oopsla-draft.pdf)
 - browsing the project in an IDE with the usual Ctrl-click convenience
 - exploring the miniboxing transformation on your own by trying to specialize certain pieces of code and checking the results (or even benchmarking the miniboxed code for your example, why not?)

This guide will walk you through each of the steps, with examples and exact commands. For a more detailed description of the miniboxing project and related projects, please see the [home page of the wiki][Home].

##Reproducing the Benchmarks

A first thing to notice about the benchmarks reported in the [OOPSLA draft paper](https://github.com/miniboxing/miniboxing-plugin/blob/wip/docs/2013-03-oopsla-draft.pdf) is that they rely on transformations done by hand based on the miniboxing transformation rules. The reasons for not using the miniboxing plugin are twofold:
 - using files coded by hand gives a much faster turnaround time for exploring new translations
 - the plugin has a limited set of language features it is capable of translating, mainly due to technical reasons. Limiting to these features would have significantly hindered exploration. Of course, as the project matures, more and more language features will be supported, but for now, the transformation is pretty basic, as you can see from the page on [[Known-Limitations]].

Fortunately, the Scala language is very versatile, allowing users to express both high and low-level features at the same time. This topic is further explored in the [[Miniboxing-Transformation-Prototyping]] page.

### Running the Standard Benchmarks

This said, the benchmarks can be ran using the `Terminal (with sbt)` link in the `Miniboxing` directory on the desktop. To run the benchmarks, you can use the `miniboxing-benchmarks/run` command. The following is an example of running this command:

```
[info] Loading project definition from /home/acc/Workspace/miniboxing-plugin/project
[info] Set current project to miniboxing (in build file:/home/acc/Workspace/miniboxing-plugin/)
> miniboxing-benchmarks/run
[warn] Potentially incompatible versions of dependencies of {file:/home/acc/Workspace/miniboxing-plugin/}miniboxing-benchmarks:
[warn]    org.scala-lang: 2.10.3-SNAPSHOT, 2.10.1, 2.10.0
[info] Compiling 1 Scala source to /home/acc/Workspace/miniboxing-plugin/tests/benchmarks/target/scala-2.10/classes...
[info] Running miniboxing.benchmarks.launch.BenchmarkingTest 
                     ideal.array.insert :  Parameters(size -> 1000):    0.01426
                     ideal.array.reverse:  Parameters(size -> 1000):    0.00617

                 ... [ after some good minutes or hours, depending on test size] ...
array.insert:
                         ideal :     0.01426 +/-   0.00012
       miniboxed dispatch mono :     ....... +/-   .......
       miniboxed dispatch mega :     ....... +/-   .......
  miniboxed dispatch w/cl mono :     ....... +/-   .......
  miniboxed dispatch w/cl mega :     ....... +/-   .......
    miniboxed standard FS mono :     ....... +/-   .......
    miniboxed standard FS mega :     ....... +/-   .......
    miniboxed standard SS mono :     ....... +/-   .......
    miniboxed standard SS mega :     ....... +/-   .......
    miniboxed standard DT mono :     ....... +/-   .......
    miniboxed standard DT mega :     ....... +/-   .......
    miniboxed standard LI mono :     ....... +/-   .......
    miniboxed standard LI mega :     ....... +/-   .......
    miniboxed standard NI mono :     ....... +/-   .......
    miniboxed standard NI mega :     ....... +/-   .......
  miniboxed standard w/cl mono :     ....... +/-   .......
  miniboxed standard w/cl mega :     ....... +/-   .......
              specialized mono :     ....... +/-   .......
              specialized mega :     ....... +/-   .......
                  generic mono :     ....... +/-   .......
                  generic mega :     ....... +/-   .......
array.reverse:
                         ideal :     0.00617 +/-   0.00001
                         .................................
array.find:
                         .................................
list.insert:
                         .................................
list.hashCode:
                         .................................
list.find:
                         .................................
```

The size of the tests can be controlled by starting `Eclipse with Miniboxing Project` and opening the `BenchmarkingTest.scala` file in the `miniboxing-benchmarks` project, in the `miniboxing.benchmarks.launch` package:
```scala
  lazy val testSizes = {
    List(1000)
  }
```
The tests can also be enabled and disabled from this file, in order to obtain the exact equivalents in the paper. Please notice that the paper runs examples on 3 million (`3000000`) elements to eliminate as much of the noise as possible. Also, please keep in mind that the paper benchmarks were executed directly on the bare metal instead of a virtual machine. Finally, the Java distribution in the virtual machine is different form the one used for the paper benchmarks: Due to licensing issues, the virtual machine comes with the `OpenJDK Java Runtime Environment 1.7.0_09` instead of the `Oracle/Sun Java SE Runtime Environment (build 1.6.0_26-b03)` used for benchmarking.

The first time you execute the benchmarks, the labels probably don't look very familiar. Below is the correspondence between labels in the paper and labels in the benchmarks:
```
    Label from benchmarks => Label from paper
------------------------------------------------------
             array.insert => ArrayBuffer.append
            array.reverse => ArrayBuffer.reverse
               array.find => ArrayBuffer.contains
              list.insert => List creation
            list.hashCode => List.hashCode
                list.find => List.contains
                     mono => Single Context
                    multi => Multi Context
                    ideal => monomorphic
       miniboxed dispatch => miniboxing with dispatcher
  miniboxed dispatch w/cl => miniboxing with dispatcher and runtime support
    miniboxed standard FS => miniboxing full-switching support
    miniboxed standard SS => miniboxing semi-switching support
    miniboxed standard DT => miniboxing decision tree support
    miniboxed standard LI => miniboxing linear if support
    miniboxed standard NI => miniboxing non-inlining full-switch support
  miniboxed standard w/cl => miniboxing full-switching and runtime support
              specialized => specialization
                  generic => generic
         MBResizableArray => ArrayBuffer
                   MBList => List
```
The authors apologize for using mismatching labels. This mismatch was caused by attempting to use the most relevant labels in the paper to better transmit the message. On the other hand, the labels in the project reflect the realities in the code.

### Running the Interpreter-only Benchmarks
In order to run the miniboxing benchmarks in interpreter-only mode one needs to modify the `ScalameterBenchTest.scala` file in the `miniboxing-benchmarks` project, in the `miniboxing.benchmarks.launch.scalameter` package:
```scala
  def test[T](transformation: String, tag: String, setup: Int => Unit, benchmark: => Unit, teardown: => Unit) = {
    performance of transformation in {
      measure method tag in {
        using(sizes) config (exec.independentSamples -> 20) setUp {
          size => testSize = size; System.gc(); setup(size); System.gc();
        } tearDown {
          teardown; size => testSize = 0
        } in {
          size => benchmark
        }
      }
    }
  }
```
The config line needs to contain `exec.jvmflags -> "-Xint"`:
```scala
        using(sizes) config (exec.independentSamples -> 20, exec.jvmflags -> "-Xint") setUp {
```
And then you can leave the computer crunching numbers for the next day. :)

### Checking the Compiled Code Size
This part will be explained later, after we describle how to compile a program and run it using the miniboxing plugin.

## Browsing the Project
If you followed the explanation so far, it is likely that you already fired up Eclipse and had a look at the benchmarks source code. You might have even Control-clicked around. For your convenience, the Eclipse projects contain sources for the libraries too, including, but not limited to: the Scala compiler and library source code, scalameter and asm bytecode generation. Just Control-click around.

The project structure mimics the different components of the program is explained in the [README file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/README.md).

Building the projects is usually done with sbt, but both sbt and Eclipse output files in the same directory, so you can use either of them. If you're planning on using Eclipse and sbt in parallel, it is advisable to turn off automatic building from Eclipse: uncheck `Build Automatically` from the `Project` menu. After this change, building is done on-demand, upon pressing Ctrl-B. Don't worry about spurious errors popping up sometimes, the project became big enough to give Eclipse some headaches. If they really disturb you, use Clean from the Project menu to clean and recompile all projects.


## Compiling your own Programs
The miniboxing plugin has been coneniently installed and configured in the Miniboxing virtual machine. The only step necessary to launch a terminal which allows access to `mb-scalac` and `mb-scala` which are the equivalents of `scalac` and `scala` with the miniboxing plugin included.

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
