<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
### We replaced the wiki by the project's website: <br/> <a href="http://scala-miniboxing.org">scala-miniboxing.org</a><br/>The wiki is kept for history's sake:

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

<img src="http://scala-miniboxing.org/mbox2-thumbnail.png" alt="Miniboxing Logo" align="left">
<br/>
### Welcome to the miniboxing plugin wiki!

To try the miniboxing plugin, you have three options:
 * [use a snapshot of the miniboxing plugin](wiki/Try-|-Miniboxing---Nightly-Snapshot) to compile your project
 * [use a virtual machine](wiki/Try-%7C-DRT-Demo-Virtual-Machine) with the project already installed
 * [install the project](wiki/Try-|-Local-installation) on your own machine

The project consists of multiple parts:
 * [the miniboxing compiler plugin](wiki/Plugin-|-Miniboxing-Plugin): The Scala compiler plugin that specializes code
 * [the miniboxing classloader](wiki/Plugin-|-Miniboxing-Classloader): The specializing classloader, which does a load-time code specialization, to ensure good performance
 * [the miniboxing runtime](wiki/Plugin-|-Miniboxing-Runtime): The runtime support, which allows miniboxed values to interact with the environment
 * [the miniboxing microbenchmarks](wiki/Plugin-|-Miniboxing-Benchmarks): The set of benchmarks used to test the performance of the miniboxed transformations
 * [the miniboxing macrobenchmarks](wiki/Plugin-|-Macrobenchmarks): Benchmarks used to simulate the effect of miniboxing on the Scala collections library
 * [the miniboxing plugin tests](wiki/Plugin-|-Miniboxing-Tests): The set of files used to check the correctness of the miniboxing plugin

Enjoy!