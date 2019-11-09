# Installation
To deploy EliteFactionTracker for your own uses, you will need to host it on a server.  
Currently, this guide only covers deployment on Linux Ubuntu servers. If you are able to write a guide for other platforms, please consider contributing here.  


## Installation on Ubuntu (Linux) Machines
**This guide assumes you have some experience with setting up Linux machines and unix command lines.**  

### Initial Install
1. To get started with EliteFactionTracker, create a directory where the tool will live in your users home directory.  
e.g. `/home/<youruser>/edft`  
Once inside the directory, clone the github repo using `git clone https://github.com/Haelnorr/EliteFactionTracker`  
  
2. The next step is to setup a virtual environment for EDFT to use. 
First, make sure the apt packaging system is updated: `sudo apt update`  
Now, install the python packages needed: `sudo apt install python3-pip python3-dev build-essential libssl-dev libffi-dev python3-setuptools`  
Install python3-venv with `sudo apt install python3-venv`  
Make sure you are in the folder you created in step 1, and do `python3 -m venv venv`  
Then, do `source venv/bin/activate` to activate the virtual environment.  
Once running in the virtual environment, run `pip3 install -r EliteFactionTracker/requirements.txt` to install the python packages required for EDFT to work.  

3. While still inside the virtual environment, you can run `python3 -m EliteFactionTracker.run` to start the tracker process. On first time running it will prompt you to enter the name of the faction you want to track. Enter the name of a faction, and watch as it downloads an initial dump for the database.
  
4. Once that is complete, you will see it starts up the EDDN Listener and Parser. At this point, end the process and you can move on to the rest of the setup.

5. Use `cd EliteFactionTracker` to enter the repo directory.
Run `flask db upgrade` to generate the database for the dashboard.

6. Exit the virtual environment context using `deactivate`


### Setting up Nginx for the dashboard
To run the dashboard, you will need to set up a webserver to operate the flask app.  
This guide will use Nginx.  
1. Install Nginx on your server. `sudo apt install nginx`
2. Next, tell the firewall to allow Nginx to serve requests to the end user:
`sudo ufw app list` lists the available apps to allow.  
Use `sudo ufw allow 'Nginx HTTP'` to allow Nginx to operate on port 80. You can check the status with `sudo ufw status`
3. Make Nginx launch at startup with `sudo systemctl enable nginx`
4. Navigate to `/etc/nginx/sites-available`
Copy the site settings file using `sudo cp /home/<youruser>/edft/EliteFactionTracker/flask_settings .`
Edit the file and change the paths and the user to match your system.  
Enable the site with `sudo ln -s /etc/nginx/sites-available/flask_settings /etc/nginx/sites-enabled`
5. Delete the default site block: `sudo rm /etc/nginx/sites-enabled/default`
5. Restart Nginx. `sudo systemctl restart nginx`


### Setting up the Tracker and Dashboard to run in the background
After the initial install, EDFT will be ready to run on your machine. As you saw from step 4 in the first section, the tracker runs and will start listening for updates from EDDN. However, if you end the process, it will no longer be listening.  
The solution to this is using **systemd**.  
With systemd we can create two new services for the tracker and dashboard and tell the system to start them up on system startup.  

1. Navigate to `/etc/systemd/system/`  
Using `sudo cp /home/<youruser>/edft/EliteFactionTracker/tracker.service .` you will copy the service file for the tracker.  
Edit the file and change the paths and the user to match your system.  
Repeat the process for the file `dashboard.service`  

2. Reload systemd with `sudo systemctl daemon-reload`

3. Test that services work.  
Using `sudo systemctl start tracker` and `sudo systemctl status tracker` you will be able to see if the service was installed correctly and can run. Do the same for the dashboard service.

4. Use `sudo systemctl enable tracker` and `sudo systemctl enable dashboard` to tell the system to start these services on startup.

5. Reboot the system and check if the two services are running.

You should now be finished the install. If you visit the IP of your server in a browser you should be presented with the dashboard. If you are, you are ready to move onto the next stage: Using the dashboard