---
Very important: The virtual machine distributed comes with Scala 2.10.0 which has a nasty interaction with the latest version of the miniboxing plugin. (I prepared a fix)[] but you'll need to apply it manually. To do so:
1. Boot up the virtual machine until the desktop pops up
2. From the `Miniboxing` directory on the desktop, launch `Terminal (with mb-scalac/mb-scala)
3. Run the following commands:
```
cd Workspace/miniboxing-plugin/
git pull origin wip
sbt clean compile test package
```
If the second command, `git pull origin wip`, produces any merge errors (highly unlikely), you can use `git reset HEAD --hard` to undo your changes and return to the vanilla version of the miniboxing plugin included in the distribution
---
TODO