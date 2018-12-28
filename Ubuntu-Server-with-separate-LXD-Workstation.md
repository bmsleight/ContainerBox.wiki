I have a nice server in my [shed](https://en.wikipedia.org/wiki/Shed), I like to use this to run a separated workstation connected to the shed-tv. The workstation is run under Linux Container (Secure by design from server) and I can limit the workstation cpu usage and memory. 

Workstation needs full graphical capability (a display manager and a desktop environment) so I used ContainerBox as set-up as per below.

## Installation of Host Server
Using ubuntu-18.04.1.0-live-server-amd64.iso
![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot_shed-server_2018-12-28_14%3A16%3A13.png)

Plain install
![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot_shed-server_2018-12-28_14%3A16%3A57.png)
![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot_shed-server_2018-12-28_14%3A20%3A49.png)
## Select snap of lxd
![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot_shed-server_2018-12-28_14%3A21%3A12.png)

`ssh shed@shed-server.lan`

![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot%20from%202018-12-28%2014-38-38.png)

Need to migrate to the snap version of lxd  
`sudo lxd.migrate`

And set up lxd  
`lxd init`
![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot%20from%202018-12-28%2014-45-04.png)

Find default route device and add it to macvlan  
`ip route show default 0.0.0.0/0`

![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot%20from%202018-12-28%2014-51-43.png)

```
lxc profile device set default eth0 nictype macvlan
lxc profile device set default eth0 parent ens3
```

Install ContainerBox

```
cd ~
git clone https://github.com/AlexandreDey/ContainerBox.git  
cd ContainerBox
./install.sh
```

## Installation of the workstation

`ContainerBox create -n shedtv -t ubuntu`

![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot%20from%202018-12-28%2014-59-49%20(edit).png)

This takes a while, about 45 mins. 

![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot%20from%202018-12-28%2016-49-56.png)

Worth making a snapshot of the new install

```
ContainerBox snapshot shedtv create NewInstall
```

## Set Up Minimal X-Windows on Host Server

```
sudo apt-get install xorg xserver-xephyr openbox 
```
![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot%20from%202018-12-28%2017-02-17.png)

Set up so that openbox runs when starting x. (Plain x-windows, without a window manager did not work for me).
```
echo "exec openbox-session" >~/.xinitrc
```

We going to need xterm within open-box
```
sudo apt-get install xterm
sudo update-alternatives --config x-terminal-emulator
```
![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot%20from%202018-12-28%2017-30-55.png)

## Set up Audio in Server and Workstation
```
sudo apt-get install pulseaudio
ContainerBox config sound shedtv pa_enable
```

![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot%20from%202018-12-28%2017-56-59.png)

## Fix some things in the Workstation
```
lxc exec shedtv /bin/bash
passwd main
su main -c /bin/bash
mkdir /home/main/.ContainerBox
exit
exit
```

![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot%20from%202018-12-28%2017-22-15.png)

## Startx
From the server, (not via ssh), login on tty1 and then issue following command
```
startx  
```
![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot_shed-server_2018-12-28_18%3A08%3A08.png)

Then just right-click, select Terminal Emulator
```
ContainerBox start -n shedtv -f yes 
```
![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot_shed-server_2018-12-28_17%3A38%3A12.png)

![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot_shed-server_2018-12-28_17%3A41%3A09.png)

Do not forget user main, not ubuntu

![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot_shed-server_2018-12-28_17%3A41%3A38.png)

Enjoy!

## Troubleshooting

* Black screen inside x-windows, no login screen, try:-
```
lxc stop shedtv
lxc start shedtv
```

* Problems with PulseAudio, try:-
```
killall pulseaudio
```


### Other Notes
Real install on a 'bare metal' server with rough notes collected. The above examples completed using KVM virtualized server (running on the server - turtles all the way down). 

