I have a nice server in my shed, which I like to use to have a separate workstation connected to my shed-TV.

## Installation Using ubuntu-18.04.1.0-live-server-amd64.iso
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

`lxc profile device set default eth0 nictype macvlan`
`lxc profile device set default eth0 parent ens3`

Install ContainerBox

`cd ~`
`git clone https://github.com/AlexandreDey/ContainerBox.git`
`cd ContainerBox`
`./install.sh`

## Set up the workstation

`ContainerBox create -n shedtv -t ubuntu`

![](https://raw.githubusercontent.com/bmsleight/ContainerBox/master/doc/screenshot/Screenshot%20from%202018-12-28%2014-59-49%20(edit).png)

This takes a while, about 45 mins. 

