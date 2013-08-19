To benchmark run the miniboxing benchmarks Graal, you will need to perform 5 steps:

* [Install miniboxing on your machine](#installing-miniboxing-on-your-machine)
* [Install the new scalameter snapshot](#installing-the-new-scalameter-snapshot)
* [Switch to the `wip-jvm` branch](#switching-to-the-wip-jvm-branch)
* [Update the Graal and benchmarks to handle miniboxing](#updating-the-graal-instalation-and-the-benchmarks)
* [Run the benchmarks](#running-the-benchmarks)

The last two steps will be presented in detail.

### Installing Miniboxing on Your Machine
To install miniboxing on your machine, see the [instructions in the installing page](Try-|-Local-installation).

**Note:** Attempting to compile the `wip-jvm` branch before installing scalameter will fail.

### Installing the new Scalameter Snapshot
This is a temporary step until the necessary change (namely [this pull request](https://github.com/axel22/scalameter/pull/19)) is accepted and the updated artifact is published.

Clone scalameter and compile it:
```bash
$ git clone https://github.com/VladUreche/scalameter.git -b other-jvms
$ cd scalameter/
$ sbt publish-local
... (coffee break)
[info] 	published scalameter_2.10 to /home/mbtest/.ivy2/local/com.github.axel22/scalameter_2.10/0.4-SNAPSHOT/poms/scalameter_2.10.pom
[info] 	published scalameter_2.10 to /home/mbtest/.ivy2/local/com.github.axel22/scalameter_2.10/0.4-SNAPSHOT/jars/scalameter_2.10.jar
[info] 	published scalameter_2.10 to /home/mbtest/.ivy2/local/com.github.axel22/scalameter_2.10/0.4-SNAPSHOT/srcs/scalameter_2.10-sources.jar
[info] 	published scalameter_2.10 to /home/mbtest/.ivy2/local/com.github.axel22/scalameter_2.10/0.4-SNAPSHOT/docs/scalameter_2.10-javadoc.jar
[info] 	published ivy to /home/mbtest/.ivy2/local/com.github.axel22/scalameter_2.10/0.4-SNAPSHOT/ivys/ivy.xml
[success] Total time: 1 s, completed 13 août 2013 15:23:24
```
Okay, that means the new scalameter compiled and is visible to the miniboxing project.

### Switching to the `wip-jvm` Branch
Now back to the miniboxing project, where we need to checkout another branch and compile it (it does not compile unless the patched scalameter is available locally):
```bash
$ cd ..
$ cd miniboxing-plugin
$ git checkout wip-jvm 
Branch wip-jvm set up to track remote branch wip-jvm from origin.
Switched to a new branch 'wip-jvm'
$ sbt update compile package test
... (coffee, you know the drill)
[success] Total time: 31 s, completed 13 août 2013 15:25:31
```

Okay, now we have miniboxing compiled and ready to run benchmarks on Graal. Now to install Graal.

### Updating the Graal Instalation and the Benchmarks
To install Graal, first follow the [instructions on its wiki](https://wiki.openjdk.java.net/display/Graal/Instructions). Once Graal is installed, you will need simulate the `java` command:
```bash
$ cd graal
$ mkdir bin
$ cd bin
$ echo '#!/bin/bash' >> java
$ echo 'cd '`pwd`'/../' >> java
$ echo './mx.sh vm $@' >> java
$ chmod u+x java
$ cd ../..
```
Okay, almost there. Now we need to set the path to Graal in the miniboxing plugin:
```bash
$ cd miniboxing-plugin
$ nano tests/benchmarks/src/miniboxing/benchmarks/launch/BenchmarkingTest.scala
```
There, add your machine's Graal parent directory to `baseDir`:
```scala
  lazy val baseDir =
    java.net.InetAddress.getLocalHost().getHostName() match {
      case "sun-laptop"   => "/home/sun/workspace/dev/"
      case "lamppc47"     => "/localhome/ureche/software/"
      case <your machine> => <path to graal>
      case _              => "./" // uh-oh, I don't know
    }
```
And now comment the lines following `HotSpot`, uncomment the lines following `Graal` and also close the last double qoute after `-XX:+BootstrapGraal`. You may also need to tune the flags passed to Graal. The code should look like:
```scala
  // the command used to start the JVM
  // HotSpot:
  // lazy val javaCommand = "java -server"
  // lazy val javaPreJDK7 = false
  // JRockit:
  //  lazy val javaCommand = baseDir + "jrockit/bin/java -jrockit -d64 -Xms4g -Xmx4g -Xss4m"
  //  lazy val javaPreJDK7 = true
  // Graal:
  lazy val javaCommand = baseDir + "graal/bin/java -graal -dsa -Xmx8g -Xms8g -Xss10m -d64 -XX:+BootstrapGraal"
  lazy val javaPreJDK7 = true
```
This should do it.

### Running the Graal Benchmarks
To run the benchmarks do:
```bash
$ sbt miniboxing-benchmarks/run
Detected sbt version 0.12.2
[info] Loading project definition from /home/mbtest/miniboxing-plugin/project
[info] Set current project to miniboxing (in build file:/home/mbtest/miniboxing-plugin/)
[warn] Potentially incompatible versions of dependencies of {file:/home/mbtest/miniboxing-plugin/}miniboxing-benchmarks:
[warn]    org.scala-lang: 2.10.3-SNAPSHOT, 2.10.1, 2.10.0
[info] Compiling 1 Scala source to /home/mbtest/miniboxing-plugin/tests/benchmarks/target/scala-2.10/classes...
[info] Running miniboxing.benchmarks.launch.BenchmarkingTest 
Bootstrapping Graal................................ in 61972 ms
Bootstrapping Graal................................ in 75502 ms
                     ideal.array.insert :  Parameters(size -> 1000000):   10.08445  Parameters(size -> 2000000):   12.55962  Parameters(size -> 3000000):   23.48103  
...
```
Don't worry about the time Graal takes to bootstrap, that's expected and does not count towards the benchmark times. The labels and details about the benchmarking are described [in the benchmarks page](Running-|-Benchmark-Numbers).

You can make the Graal compiler crash by enabling a single line:
```bash
$ cd miniboxing-plugin
$ nano tests/benchmarks/src/miniboxing/benchmarks/launch/tests/HardcodedMiniboxingSimpleTestFS.scala
uncomment line 218:
          // Doing this will crash Graal with the following stack trace:
          array_find(array_reverse(array_insert()))
          //  scope: Compiling.GraalCompiler.FrontEnd.HighTier.Lowering (BEFORE_GUARDS).IncrementalCanonicalizer.Lowering iteration 0.Schedule.InterceptException
          //  Exception occurred in scope: Compiling.GraalCompiler.FrontEnd.HighTier.Lowering (BEFORE_GUARDS).IncrementalCanonicalizer.Lowering iteration 0.Schedule.InterceptException

```
The stack trace should be:
```
          //  scope: Compiling.GraalCompiler.FrontEnd.HighTier.Lowering (BEFORE_GUARDS).IncrementalCanonicalizer.Lowering iteration 0.Schedule.InterceptException
          //  Exception occurred in scope: Compiling.GraalCompiler.FrontEnd.HighTier.Lowering (BEFORE_GUARDS).IncrementalCanonicalizer.Lowering iteration 0.Schedule.InterceptException
          //  Context obj java.lang.NullPointerException
          //  Context obj com.oracle.graal.phases.schedule.SchedulePhase@18f01d41
          //  Context obj com.oracle.graal.phases.common.LoweringPhase$Round@1f64f1b4
          //  Context obj com.oracle.graal.phases.common.IncrementalCanonicalizerPhase@faa7860
          //  Context obj com.oracle.graal.phases.common.LoweringPhase@b0ba210
          //  Context obj com.oracle.graal.compiler.phases.HighTier@1309bc25
          //  Context obj StructuredGraph:36901{HotSpotMethod<MBResizableArray_class_J.contains_J(long, byte)>}
          //  Use -G:+DumpOnError to enable dumping of graphs on this error
          //  Context obj com.oracle.graal.hotspot.amd64.AMD64HotSpotRuntime@2bd816a1
          //  Context obj DebugDumpScope[3387]
          //  java.lang.NullPointerException
          //    at com.oracle.graal.nodes.cfg.ControlFlowGraph.commonDominator(ControlFlowGraph.java:338)
          //    at com.oracle.graal.phases.schedule.SchedulePhase$CommonDominatorBlockClosure.apply(SchedulePhase.java:658)
          //    at com.oracle.graal.phases.schedule.SchedulePhase.blocksForUsage(SchedulePhase.java:781)
          //    at com.oracle.graal.phases.schedule.SchedulePhase.latestBlock(SchedulePhase.java:628)
          //    at com.oracle.graal.phases.schedule.SchedulePhase.assignBlockToNode(SchedulePhase.java:477)
          //    at com.oracle.graal.phases.schedule.SchedulePhase.assignBlockToNodes(SchedulePhase.java:445)
          //    at com.oracle.graal.phases.schedule.SchedulePhase.run(SchedulePhase.java:345)
```

Btw, the entire benchmark should take around 6 hours.