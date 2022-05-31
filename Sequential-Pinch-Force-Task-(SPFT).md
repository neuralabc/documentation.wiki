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
2. Ensure that the config file says `valuesLeft`, as `valuesRight` will not work!
- For example:
- blocks:
  - name: "block1"
   -instructions: "Block1 starting"
   -instructionsDuration: 2000
   -feedback: "Block1 finished"
   -feedbackDuration: 2000
   -interTrialInterval: 1000
   -trials:
      - name: "1_LRN"
        sequenceRef: "pulse"
sequences:
  pulse:
    frequency: 80
    valuesLeft: [0.4333, 0.4333, 0.4381, 0.4381, 0.4429, 0.4429, 0.4476, 0.4524, 0.4571, 0.4667, 0.4762, 0.4857, 0.4952]

To open java:
1. Open command prompt, type `cd` and press `enter`
2. Copy the address of the folder that contains the spft-1.0-SNAPSHOT-jar-with-dependencies file and press `enter`
3. Type `java -jar spft-1.0-SNAPSHOT-jar-with-dependencies.jar`



# Some other heading
## Some other subheading