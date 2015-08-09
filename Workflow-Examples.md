To begin, run an experiment without graphics, persistent, and storing historical information:

    narjillos --fast --persistent --history

You can also use the short forms of arguments:

    narjillos -f -p -h

Let it run for a while. The experiment will be saved to a file every ten minutes, and this file will also include history (like the whole genealogical tree). The name of the file will be something like _143146345-0.5.0.exp_. The filename format is _\<random experiment seed>-\<version of narjillos>.exp_.

The experiment file contains the current state of the experiment, and also a whole lot of historical information that you can peek into with the _lab_ and _dnabrowser_ programs. Here are some of the things you can do.

### See the path of evolution

Identify the "primary" DNA in the current gene pool - that is, the DNA that is the least different from other DNAs in the current pool. This is an example of "successful" DNA.

    ./bin/lab 143146345-0.5.0.exp --primary

You'll get a DNA identification serial - for example, say you get id 268828.

Now export the whole germline of the primary DNA - that is, the line of DNAs that goes from the original ancestor to the primary DNA, through the generations. Save it to a file:

    ./bin/lab 143146345-0.5.0.exp --germline 268828 > germline.txt

Now open the file with the DNA browser:

    ./bin/dnabrowser germline.txt

You will see the original ancestor on the screen. Walk through generations with the left/right arrows, until you reach the current primary DNA. See how evolution is shaping the body of the creatures?

### Analyze history in a spreadsheet

The experiment contains historical data, like the population or the amount of food at various points in time. You can export this data as a CSV, where each line is a sample:

    ./bin/lab 143146345-0.5.0.exp --history > history.csv

Open the _history.csv_ file in a spreadsheet and have fun making charts, or anything you want to do with it.

