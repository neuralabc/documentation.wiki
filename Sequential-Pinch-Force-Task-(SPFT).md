# Overview

# Task code and program
- the task is distributed as a compiled java `.jar` file, which can be run on any computer (linux, windows, mac) with java 17
- source code and all of the specific details for running the program can be found here: [spft-java](https://github.com/neuralabc/spft-java/)

# Running an experiment
This is what you need to do when you are running a SPFT experiment in the lab!

**To run a SPFT experiment with the right hand:**
1. Open the config file to check or edit the inputs.
- You may delete or add blocks and trials to the experiment.
- You may also edit the sequences that will be followed.
2. Ensure that under sequences the config file says `valuesLeft`, as `valuesRight` will not work!
- Once the config file is ready to use, you have to open java:
1. Open command prompt, type `cd` and press `enter`
2. Copy the address of the folder that contains the spft-1.0-SNAPSHOT-jar-with-dependencies file and press `enter`
3. Type `java -jar spft-1.0-SNAPSHOT-jar-with-dependencies.jar`



# Some other heading
## Some other subheading