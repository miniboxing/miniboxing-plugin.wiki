### Before you start, Very Important
The virtual machine distributed comes with Scala 2.10.0 which has a nasty interaction with the latest version of the miniboxing plugin. [I prepared a fix](https://github.com/miniboxing/miniboxing-plugin/commit/a1250ba2dccaa198144be390f560a63e85a0c2e0) but you'll need to apply it manually. To do so:
 * Boot up the virtual machine until the desktop pops up
 * From the `Miniboxing` directory on the desktop, launch `Terminal (with mb-scalac/mb-scala)
 * Run the following commands:
```
cd Workspace/miniboxing-plugin/
git pull origin wip
sbt clean
sbt compile 
sbt package
sbt test
```
 * From then on, you can continue using the virtual machine as normal. Sorry for the complication!

If the second command, `git pull origin wip`, produces any merge errors (highly unlikely), you can use `git reset HEAD --hard` to undo your changes and return to the vanilla version of the miniboxing plugin included in the distribution

***

TODO