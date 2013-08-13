To benchmark with Graal, you will need to perform 3 steps:

* Install miniboxing on your machine
* Install the new scalameter snapshot
* Switch to the `wip-jvm` branch (which should now compile)
* Update the Graal and benchmarks to handle miniboxing

The last two steps will be presented in detail.

## Installing Miniboxing on Your Machine
To install miniboxing on your machine, see the [instructions in the installing page](Running-Miniboxing-on-Your-Machine).

**Note:** Attempting to compile the `wip-jvm` branch before installing scalameter will fail.

## Installing the new Scalameter Snapshot
This is a temporary step until the necessary changes (namely [this pull request](https://github.com/axel22/scalameter/pull/19) is accepted) and the updated artifact is published.

Clone scalameter and compile it:

## Switching to the `wip-jvm` Branch

## Update the Graal Instalation and the Benchmarks
TODO