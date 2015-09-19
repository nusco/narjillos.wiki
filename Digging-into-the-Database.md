If you run Narjillos with the _-s_ switch, it will save its state periodically to an _.exp_ file. The file is actually a [SQLite](https://www.sqlite.org/) database.

The database saves three things in three separate tables. This data is then used by the _lab_ program to do analysis - but if you wish, you can peek into it with any SQLite client. In case you do, here is how the data is structured and saved.

1. The _DNA_ table contains all the DNA strands that are generated in the pool. They get saved as soon as they're generated, so this table is always updated to the very last event in your experiment.

2. The _HISTORY_ table contains statistics for the whole ecosystem - such as the number of creatures, the amount of food, and the like. It's saved every 1000 ticks (which means every handful of seconds).

3. The _EXPERIMENT_ table contains a single row that contains the current state of the experiment, serialized to a large JSON blob. This is saved every ten minutes.

One last note about the _EXPERIMENT_ table. If you find that there are two rows in this table, this means that by sheer coincidence, you interrupted your experiment right in the middle of a save. Narjillos uses this temporary redundancy to avoid losing data if the program is interrupted during the long blob-saving update. Don't worry - the program will automatically clean up the potentially half-saved second row when you load an experiment. Just pick up the experiment again, and everything will be clean.

When you start an existing experiment, the program de-serializes the JSON blob in _EXPERIMENT_ and then continues the experiment, generating updates for the _DNA_ and _HISTORY_ table. This entire mechanism means that the content of _EXPERIMENT_ will generally lag up to 10 minutes behind the content of _HISTORY_, which in turn will lag up to 1000 ticks behind the content of _DNA_. This is not a problem, because experiments are strictly deterministic. So, even if an experiment generates a _HISTORY_ or _DNA_ update that is already in the database, it will generally be the same data (with a few irrelevant differences, like the _RUNNING_TIME_ column in the _HISTORY_ table). The program will just skip updates to data that is already in the database.