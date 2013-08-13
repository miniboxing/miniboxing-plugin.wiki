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

 - [reproducing the numbers](running-reproducing-the-numbers) reported in the [OOPSLA draft paper](https://github.com/miniboxing/miniboxing-plugin/blob/wip/docs/2013-03-oopsla-draft.pdf)
 - [browsing the project in an IDE](running-browsing-in-eclipse) with the usual Ctrl-click convenience
 - [exploring the miniboxing transformation](running-exploring-transformation) on your own by trying to specialize certain pieces of code and checking the results (or even benchmarking the miniboxed code for your example, why not?)

This guide will walk you through each of the steps, with examples and exact commands. For a more detailed description of the miniboxing project and related projects, please see the [home page of the wiki](Home).
