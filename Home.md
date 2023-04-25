Welcome to the documentation wiki!
This page provides access to all documentation for processes and software used within NeuralABC.

# Essential resources
- [Neuroanatomy and Neuroscience Resources](https://github.com/neuralabc/documentation/wiki/Neuroanatomy-and-Neuroscience-Resources-(basics--))
- Interactive functional networks on the web [Neurosynth](https://www.neurosynth.org/)

# Useful code snippets and descriptions
- [Generating parcels and computing summaries for subsequent analysis](https://github.com/neuralabc/documentation/wiki/Generating-parcels-and-computing-summaries-for-subsequent-analysis)
- [Bayesian analysis with pymc3](https://github.com/neuralabc/documentation/wiki/Bayesian-data-analysis-with-pymc3)

# Resources for New Students
- [Getting Keys and PERFORM keycard access](https://github.com/neuralabc/documentation/wiki/Access-Card-and-Lab-Keys)
- Applying for travel awards (Graduate Students)
  - [Departmental/Faculty/University](https://github.com/neuralabc/documentation/wiki/Travel-awards)

# Experimental setups, code, and instructions
- [SPFT (Sequential Pinch-Force Task)](https://github.com/neuralabc/documentation/wiki/Sequential-Pinch-Force-Task-(SPFT))

# Data manipulation and storage
- [Dicom to BIDS format conversion](https://github.com/neuralabc/documentation/wiki/Converting-dicom-to-BIDS-format-.nii.gz---a-walkthrough)

# Working with the machines in the lab
## Using the VPN
- [Setting up VPN access to lab computers](https://github.com/neuralabc/documentation/wiki/VPN-Access)
## A comprehensive overview
1. [Intro Guide: Welcome](https://github.com/neuralabc/documentation/wiki/Introductory-Guide-Part-1-%E2%80%94-Welcome-to-the-Neural-ABC-Lab-and-Linux!)
2. [Intro Guide: Python](https://github.com/neuralabc/documentation/wiki/Introductory-Guide-Part-2-%E2%80%94-Introduction-to-Python-(CrashCourse))
3. [Intro Guide: Additional Resources](https://github.com/neuralabc/documentation/wiki/Introductory-Guide-Part-3--%E2%80%94-Cool-Resources-to-Help-EVERYONE)

## Running processes while logged out
2022 Update: The **tmux mitigation steps listed below are no longer required**. Legacy details listed below for posterity, will be removed in future versions of this document.

- Running multiple persistent terminal sessions with tmux: [(What is tmux?)](https://linuxize.com/post/getting-started-with-tmux/)
- See [here](https://github.com/neuralabc/documentation/wiki/Reducing-number-of-terminals-and-saving-terminals-with-tmux-(Linux)) for a lab-based overview of tmux

***

We previously ran KDE Neon for the lab machines, which comes with loads of benefits and a few drawbacks. One drawback is that the current implementation of systemd does not play very well with our logins and logouts and, without going into any [details](https://github.com/gdevenyi/neuralabc_ansible/commit/cf63bd387bc216e74c3fc2c1ecd0478eaa68e4be), it means that running processes and analyses when you are not physically logged in is more difficult than just running it inside a tmux session [(what is tmux?)](https://linuxize.com/post/getting-started-with-tmux/). See [here](https://github.com/neuralabc/documentation/wiki/Reducing-number-of-terminals-and-saving-terminals-with-tmux-(Linux)) for a lab-based overview of tmux. 


~~As of now, existing users need to add an alias to their .bashrc file. After logging out and back in, the tmux command should work as expected, including setting up tunnels for [jupyter lab / notebook](https://github.com/neuralabc/documentation/wiki/Introductory-Guide-to-Neural-ABC-Lab,-Jupiter-Notebook-and-Python-Coding)!.~~

~~Edit the file /home/.bashrc with your favourite editor, e.g.,: ```kwrite ~/.bashrc``` or ```nano .bashrc``` and add the following line to the end:~~
```
alias tmux="loginctl enable-linger; systemd-run --user --scope tmux"
```

~~This may not be necessary on some systems (as they get updated) and is in a bit of flux. If, after adding the alias, logging out, and logging back in, you receive the following error:~~
```
tmux
Failed to create bus connection: No such file or directory
```

~~then you can use `which tmux` to identify the location of tmux and run it directly. Or, you can comment out the line in your .bashrc by placing a `#` as the first character.~~

If neither of these approaches results in a persistent tmux session, please:
1. contact your friendly support staff, since you won't be able to do this without root access!
2. do a quick check of `/etc/systemd/logind.conf` and set `KillUserProcesses=no`
3. restart systemd-logind.service `sudo systemctl restart systemd-logind`

***

# Applying ANTs Transforms
https://github.com/neuralabc/documentation/wiki/antsApplyTransforms----Forward-and-inverse-warps-for-warping-images
