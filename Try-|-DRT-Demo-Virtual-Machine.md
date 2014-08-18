<img src="http://scala-miniboxing.org/mbox2-thumbnail.png" alt="Miniboxing Logo" align="left">

This page accompanies the [**Data Representation Transformation virtual machine**](http://chara.epfl.ch/~ureche/DRT-VM.tar.gz) ([alternative download here](https://www.dropbox.com/s/phxv9jefraagr2a/DRT-VM.tar.gz), `sha1sum: e999a2b3...`, 2.5GB archive, 6GB virtual machine, 4GB of RAM necessary, created with [VMWare Player](https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_player/6_0)) which supplements the [Unifiying Data Representation Transformations paper](https://github.com/miniboxing/miniboxing-plugin/blob/wip/docs/2014-03-ldl-draft.pdf?raw=true). 

This virtual machine contains the tree artifacts in the described in the paper, namely:

* the miniboxing Scala compiler plugin - [github souce](https://github.com/miniboxing/miniboxing-plugin) - also described on [scala-miniboxing.org](http://scala-miniboxing.org)
* the value class Scala compiler plugin (internal name *valium*) - [github souce](https://github.com/miniboxing/value-plugin)
* the staging Scala compiler plugin (internal name *stagium*) - [github souce](https://github.com/miniboxing/staging-plugin)

The virtual machine comes with the three projects pre-installed. You can use the Scala compliler with the corresponging plugin by invoking `mb-scalac`, `va-scalac` and `st-scalac` in any directory in the virtual machine. Futhermore, benchmarks for the three plugins are available in the virtual machine, along with Eclipse projects that allow quickly browsing the source code. 

**Please note that what the [Unifiying Data Representation Transformations paper](https://github.com/miniboxing/miniboxing-plugin/blob/wip/docs/2014-03-ldl-draft.pdf?raw=true) calls the `convert phase` is called `coerce phase` in the plugin implementation and in the descriptions. The name will be updated in a future update of the paper.**

The following points will guide you to quickly validate the artifact descriptions from the paper. The descriptions also give the output of the commands, so they are self-contained. Yet, we kindly ask readers to poke around, try different examples and see how they work independently of the descriptions:

 * the miniboxing plugin
   * [getting started with a few simple transformations](https://github.com/miniboxing/miniboxing-plugin/wiki/Running-|-Running-the-Plugin)
   * [running advanced transformations with data representation conversions](https://github.com/miniboxing/miniboxing-plugin/wiki/Running-|-Data-Representation)
   * [benchmarking the transformed code](https://github.com/miniboxing/miniboxing-plugin/wiki/Running-|-Macrobenchmarks) and [running the test suite](https://github.com/miniboxing/miniboxing-plugin/wiki/Plugin-|-Miniboxing-Tests)
   * [exploring the source code of the miniboxing plugin](https://github.com/miniboxing/miniboxing-plugin/wiki/Running-|-Exploring-in-Eclipse)
 * the value class plugin (internal name *valium*)
   * [introduction to the value classes and the plugin](https://github.com/miniboxing/value-plugin/wiki/Introduction)
   * [transformation description](https://github.com/miniboxing/value-plugin/wiki/Transformation)
   * [benchmarking the transformed code](https://github.com/miniboxing/value-plugin/wiki/Benchmarks) and [running the test suite](https://github.com/miniboxing/value-plugin/wiki/Test-Suite)
   * [exploring the source code](https://github.com/miniboxing/value-plugin/wiki/Source-Code)
 * the staging plugin (internal name *stagium*)
   * [introduction to staging](https://github.com/miniboxing/staging-plugin/wiki/Introduction)
   * [transformation description](https://github.com/miniboxing/staging-plugin/wiki/Transformation)
   * [exploring the plugin](https://github.com/miniboxing/staging-plugin/wiki/Exploration) and [running the test suite](https://github.com/miniboxing/staging-plugin/wiki/Test%20Suite)
   * [exploring the source code](https://github.com/miniboxing/staging-plugin/wiki/Source%20Code)

**Note:** This virtual machine supersedes the earlier [Miniboxing Virtual Machine](https://github.com/miniboxing/miniboxing-plugin/wiki/Try-|-Miniboxing-Virtual-Machine), which contains a very early version of the miniboxing plugin and corresponds to the [Miniboxing OOPSLA'13 paper](https://github.com/miniboxing/miniboxing-plugin/blob/wip/docs/2013-07-oopsla-preprint.pdf?raw=true).