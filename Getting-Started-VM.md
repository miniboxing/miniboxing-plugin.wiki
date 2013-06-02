### VERY IMPORTANT: Before you start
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

TODO