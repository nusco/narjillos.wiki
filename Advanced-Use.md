Here are a few advanced uses in case you really get serious with this program. All of this stuff is a work in progress, so it will change. I hope to make the scripts' arguments more user friendly in the future.

* In the distribution's _bin_ directory, you'll find two additional commands: _experiment_ and _petri_. Run them with _./bin/experiment_ and _./bin/petri_ (reverse the slashes if you're running Windows).

* Start an experiment with _experiment_ instead of _narjillos_ to run it without graphics. This is really fast. It's also persistent (see below).

* Run _petri_ or _experiment_ with the _--persistent_ argument, the program will save the experiment to an _.exp_ file every 10.000 ticks. If you interrupt the experiment for any reason (like restarting your computer), you can pass the name of these files (without extension) as a parameter to either _experiment_ or _petri_. If you do this, the command will pick up the experiment from the last saved state. This allows you to run very long experiments. You can even start an experiment in _experiment_, run it for a while at maximum speed, interrupt it and then pick it back up in _petri_ to see what happened.

* Experiments are deterministic. Each experiment has a name composed of a random seed, plus the current version of the application. Experiments with the same identifier will give exactly the same results over time.

* Very long experiments need a lot of memory to store the history of the gene pool, so your simulation will run out of memory at some point. To avoid that, both _petri_ and _experiment_ allocate a lot of memory when starting the JVM. In contrast, the default _narjillos_ script starts with the default maximum heap size - so it will eventually fail if you leave it running for a very long time. If you want to allocate more or less memory in either _experiment_ or _petri_, you can edit the _-Xmx4096M_ and _-Xms4096M_ arguments in the two scripts.