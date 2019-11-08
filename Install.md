# Installation (This guide is a work in progress)
To deploy EliteFactionTracker for your own uses, you will need to host it on a server.  
Currently, this guide only covers deployment on Linux servers. If you are able to write a guide for other platforms, please consider contributing here.  


## Installation on Linux Machines
**This guide assumes you have some experience with setting up Linux machines and unix command lines.**  

### Initial Install
1. To get started with EliteFactionTracker, create a directory where the tool will live in your users home directory.  
e.g. `/home/user/edft`  
Once inside the directory, clone the github repo using `git clone https://github.com/Haelnorr/EliteFactionTracker`  
  
2. The next step is to setup a virtual environment for EDFT to use. Navigate back to the parent folder you created in step 1, and do `python3 -m venv venv`  
Then, do `source venv/bin/activate` to activate the virtual environment.  
Once running in the virtual environment, run `pip3 install -r EliteFactionTracker/requirements.txt` to install the python packages required for EDFT to work.  

3. While still inside the virtual environment, you can run `python3 -m EliteFactionTracker.run` to start the tracker process. On first time running it will prompt you to enter the name of the faction you want to track. Enter the name of a faction, and watch as it downloads an initial dump for the database.
  
4. Once that is complete, you will see it starts up the EDDN Listener and Parser. At this point, end the process and you can move on to the rest of the setup.


### Setting up the Tracker and Dashboard to run in the background
After the initial install, EDFT will be ready to run on your machine. As you saw from step 4 in the previous section, the tracker runs and will start listening for updates from EDDN. However, if you end the process, it will no longer be listening.  
The solution to this is using **systemd**.  
With systemd we can create two new services for the tracker and dashboard and tell the system to start them up on system startup.  

1. Navigate to _service file directory_