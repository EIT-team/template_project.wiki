### Setup Putty

Create a SSH session in [Putty] (http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) (or installed through [ninite](http://www.ninite.com)) 
for "old" workstation or workstation 1 (Ania's desk):
```
Hostname: 128.40.160.22
Port: 22
```

for "new" workstation or workstation 2 (Rabeya's desk):
```
Hostname: 128.40.160.112
Port: 22
```

All commands shown are entered through this putty session.

### Create user account
Login into the admin account ``eit`` (ask a grown up for the admin account password) and make a new account with name _newuser_ based on [this](https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-an-ubuntu-14-04-vps)
```
sudo adduser newuser
```
N.B this was previously `useradd' but that creates problems with tab and uparrow etc.!


set password for this user, and leave all other fields empty if you want

### Login to the new account and setup VNC
Logout of the admin account by closing the Putty session. Load the putty session again but login to _newuser_. 

Create a VNC session on an unused port, we will use 12 in this example ``vncserver :12``. if this is your first time running vnc then you will have to set a password for future connections - *MAKE THIS MEMORABLE!*

If this works you should get output like:

``` 
New 'X' desktop is eit-Precision-T7600:12

Starting applications specified in /home/james/.vnc/xstartup
Log file is /home/james/.vnc/eit-Precision-T7600:12.log
```

### Setup VNC tunnelling in Putty

Add a new forwarded port in the Putty Configuration menu under `Connection --> SSH --> Tunnels`. 

Enter the source port number: `59__`, where __ is the port number. In this example: `5912`. 

Enter the destination in the format "hostname:port", where __ is the port number: `localhost:59_`. In this example: `localhost:5912`.

Save the added port.

### Killing vnc sessions
If your vnc session crashes, or for some reason stops working, it can be terminated by ``vncserver -kill :port`` where **port** is the port number to kill.

If you are not sure what vncservers you have running, this command _should_ show ports which are currently being used and the user who started it:

```ps -ef | grep -oP "Xvnc :[0-9]*.*\)"```

### Editing VNC settings - Old workstation only

By default the vnc config is broken, so you need to change the file ``~/.vnc/xstartup``. If you are feeling brave you can do this in vim `` vim ~/.vnc/xstartup``. The only two lines you need are:
```
xrdb $HOME/.Xresources
startxfce4 &
```
Comment out all other lines. 

### Reload VNC and open VNC viewer
You need to restart the VNC session to use the new settings so kill the process ``vncserver -kill :12`` and open it again (here shown with bigger desktop size) ``vncserver :12 -geometry 1600x900`` 

Open [VNC Viewer](https://www.realvnc.com/download/viewer/), and enter ``localhost:12`` as the address. Hit *connect* and enter the password you set earlier. This should be it. Hooray!

### Change default programs - old workstation only
By default the terminal and file explorer programs dont work correctly. Change them through Applications Menu > Settings > Preferred Applications. Then on the utilities tab change **File Manager** to *Nautilus* and **Terminal Emulator** to *Xfce Terminal* or *X terminal*

### Terminal up and down arrows not working!?
Getting `^[[A`, `^[[B`, `^[[C` or `^[[D`? This is caused by using `useradd` command which doesnt even setup bash correctly. Thanks to a fix [here](https://askubuntu.com/questions/325807/arrow-keys-tab-complete-not-working?newreg=b596364f2933494eaac75c0123f151eb)

```
sudo chsh -s /bin/bash <username>
```


### Fix Terminal Editor - old workstation only
By default the Terminal has some annoying things like missing tab completion. A fix for that was found [here](https://stackoverflow.com/questions/23418831/command-line-auto-complete-tab-key-not-work-in-terminal-for-ubuntu/29771309#29771309?newreg=a539c3b2ea61469e96c04097f09532f6)

add the following lines to your ``.bashrc``, this should make tab completion work with ctr+tab 

``` 
if [ -f /etc/bash_completion ]; then
    . /etc/bash_completion
fi
```

now lets make tab autocomplete work with tab. open ``~/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-keyboard-shortcuts.xml`` and change the line 

``` 
<property name="&lt;Super&gt;Tab" type="string" value="switch_window_key"/>
 ```
to 
``` 
<property name="&lt;Super&gt;Tab" type="empty"/>
```

Kill your session and open it again, and enjoy a normal terminal!

