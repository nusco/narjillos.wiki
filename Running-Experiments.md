The key to running experiments are the __--fast__ and __--persistent__ options.

## _--fast_

    narjillos --fast

This runs the program in _Fast Mode_: there are no graphics, and the calculations are executed in parallel (depending on how many cores your CPU has). It's quite fast, especially if you run it on multiple cores. So you don't have to wait many hours for evolution to do its job: you can get some interesting results in a few tens of minutes.

## _--persistent_

    narjillos --persistent

Saves the experiment to an _.exp_ file ten minutes after starting it, and then updates the file every ten minutes after that. The name of the file is something like _774012997-0.5.0.exp_, where _774012997_ is the experiment's random seed and _0.5.0_ is the version of Narjillos.

If you interrupt the experiment for any reason, you can pass the name of this file as an argument to _narjillos_ and pick up the experiment from the last saved state. This allows you to run very long experiments.

## _--history_

    narjillos --persistent --history

This saves both the state of the dish, and the experiment history. (As of the latest commit, the history goes to a separate _.history_ file - I'll unify the _.exp_ and _.history_ files soon). The history is useful for [lab analysis](https://github.com/nusco/narjillos/wiki/Analyzing-Data).

## My workflow for long experiments

1. I start an experiment and let it run for at least the first 10 minutes:

        narjillos --fast --persistent

2. After a while, I kill the process and look for the _.exp_ file that it left behind, named something like _774012997-0.5.0.exp_.

3. I load the file in normal (non-Fast) mode to get the graphics and see what is happening:

        narjillos 774012997-0.5.0

4. If I decide to continue the experiment then I exit the program and pick up from when I started using Fast Mode:

        narjillos 774012997-0.3.0 --fast

Note when you load the experiment from a file, it's automatically persisted - so you don't need the __--persistent__ option.

5. I go back to 2.

At some point I usually stop the experiment and [analyze its historical and genetic data](https://github.com/nusco/narjillos/wiki/Analyzing-Data).

Run _narjillos --help_ to see other command-line arguments.