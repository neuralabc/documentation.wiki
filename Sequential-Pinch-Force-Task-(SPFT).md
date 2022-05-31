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

Once the config file is ready to use, you have to open java:

3. Open command prompt, type `cd`, and press `enter`

4. Copy the address of the folder that contains the spft-1.0-SNAPSHOT-jar-with-dependencies file and press `enter`

5. Type `java -jar spft-1.0-SNAPSHOT-jar-with-dependencies.jar`

Once java opens:

6. Load the config file `SPFT_R_testing.yml`

7. Write the participant id and press `enter`

8. Enable the `left force device` while keeping the right force device disabled, set the `left MVC` to 5000, and press `enter`

9. Click on `start`

10. For the experiment to begin, press `5` 

# Altering the display of the bars
When running the SPFT experiment with the right hand, you might want to change the display of the bars - leaving the reference bar to the left of the participant and the force bar to the right.

To do this, you have to:
1. Open command prompt, type `cd`, and press `enter`

2. Copy the address of the folder that contains the spft-1.0-SNAPSHOT-jar-with-dependencies file and press `enter`

3. Type `java -jar spft-1.0-SNAPSHOT-jar-with-dependencies.jar`

4. Type `java -jar -Dspft.ui.bars.referenceOutside=true spft-1.0-SNAPSHOT-jar-with-dependencies.jar`
 
# Some other heading
## Some other subheading