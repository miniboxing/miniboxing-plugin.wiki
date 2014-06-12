* In the [Miniboxing Virtual Machine](Try-|-Virtual-Machine):
If you followed the explanation so far, it is likely that you already fired up Eclipse and had a look at the benchmarks source code. You might have even Control-clicked around. For your convenience, the Eclipse projects contain sources for the libraries too, including, but not limited to: the Scala compiler and library source code, scalameter and asm bytecode generation. Just Control-click around.
* In the [local installation](Try-|-Local-installation):
You should have installed Eclipse with the Scala IDE on your machine and loaded the project up, if not, see the [local installation](Try-|-Local-installation) page.

The project structure mimics the different components of the program is explained in the [README file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/README.md).

Building the projects is usually done with sbt, but both sbt and Eclipse output files in the same directory, so you can use either of them. If you're planning on using Eclipse and sbt in parallel, it is advisable to turn off automatic building from Eclipse: uncheck `Build Automatically` from the `Project` menu. After this change, building is done on-demand, upon pressing `Ctrl-B`. Don't worry about spurious errors popping up sometimes, the project became big enough to give Eclipse some headaches. If they really disturb you, use `Clean` from the `Project` menu to clean and recompile all projects.

For more information on the project components, check out the [home page](home) of the project.

### Next Steps

You can continue with the following resources:

 * [**The main page of the DRT virtual machine page**](https://github.com/miniboxing/miniboxing-plugin/wiki/Try-|-DRT-Demo-Virtual-Machine)