In the official repository, you find an [exemple of full deployment of the OpenAirInterface System](https://github.com/OPENAIRINTERFACE/openair-cn/wiki/Full-Deployment-of-OAI-system). Here you are going to find another one.

All the following text is based on the openAirInterface official documentation available in
* [openair-cn](https://github.com/OPENAIRINTERFACE/openair-cn/wiki/)
* [openair-cn-cups](https://github.com/OPENAIRINTERFACE/openair-cn-cups/wiki/)
* [openairinterface5g](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/)

# 1. Test Environment

![Experimental-environment](https://media.githubusercontent.com/media/navarrothiago/masters/master/imgs/experimental-environment.png)

## Hardware

For more information about hardware requirements for eNBs and UE, see [here](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/OpenAirSystemRequirements#hardware-requirements-readme).
For more information about hardware requirements for EPC, see (**I have not found it!!**).

**Host1**
* CPU: Intel(R) Core(TM) i5-10210U CPU
* Memory: 8GB
* Network Device-1: Intel Wireless-AC 9462  
* Network Device-2: ICS Advent DM9601 Fast Ethernet Adapter
* USB: v3.0 Host Controller
* VM1 - EPC: CPU: 2 core
* VM1 - EPC: Memory: 2GB
* VM1 - EPC: Virtual Network Device-1
* VM1 - EPC: Virtual Network Device-2

**Host2**
* CPU: Intel(R) Core(TM) i7-2637M CPU **(NOT RECOMEND BY OAI)**
* Memory: 4GB
* Network Device-1: Intel Wireless Centrino Advanced-N 6230
* USB: v3.0 Host Controller

##  Other Devices

* USRP B210
* Wireless AP Router
* UE COTS - Motorola MotoG7

## Software

For more informataion about operating system, see [here](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/OpenAirKernelMainSetup#recommended-operating-system-versions) for eNB and [here](https://github.com/OPENAIRINTERFACE/openair-cn/wiki/OpenAirSoftwareSupport) for the core network.

<a name="hwHost1"></a> **Host1** 
* OS: Manjaro v18.0
* Kernel: 5.4.30-1
* VM1 - EPC: QEMU/KVM 
* VM1 - EPC: OS: Ubuntu Server v18.04
* VM1 - EPC: Repo: openair-cn: v2020.w13
* VM1 - EPC: Repo: openair-cn-cups: v1.0.0

<a name="hwHost2"></a>**Host2**
* OS: Xubuntu v18.04
* Kernel: 5.3.0-45-lowlatency
* Repo: openairinterface5g: v1.2.1


## [Host1] - Create Virtual Machine on Manjaro 

1. [Install KVM/QEMU on Manjaro](https://www.fosslinux.com/2484/how-to-install-virtual-machine-manager-kvm-in-manjaro-and-arch-linux.htm)
1. [Download Ubuntu Server v18.04](http://releases.ubuntu.com/18.04.4/ubuntu-18.04.4-live-server-amd64.iso)

Now, it is possible to create the virtual machine using KVM. You can use a GUI like Virtual Machine Manager or CLI with QEMU API, for instance. See [here](https://help.ubuntu.com/community/KVM/VirtManager) how to create a virtual machine with ubuntu operating system. Guest hardware information (e.g. number of core, memory) see [here](#hwHost1).

Check if the there is a connection configuratation as described below.
![vmm-connection](https://github.com/navarrothiago/masters/blob/master/imgs/vmm-connection-details.png)

Besides, check if the you there is an adicional NIC and configured correctly, as described below.
![nic1](https://github.com/navarrothiago/masters/blob/master/imgs/vmm-nic1.png)
![nic2](https://github.com/navarrothiago/masters/blob/master/imgs/vmm-nic2.png)


## [VM1] Install Packages in Guest 
In guest, open terminal.

```
sudo apt update
sudo apt upgrade -y
sudo apt install openssh-server git curl vim tmux
```


## [VM1] Network Setup

### Netplan configuration
Before configure the network, check your interfaces available

```
ip link
```

The output is something like this
```
2: enp1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
    link/ether 52:54:00:ec:8d:3d brd ff:ff:ff:ff:ff:ff
    inet 192.168.15.14/24 brd 192.168.15.255 scope global enp1s0
       valid_lft forever preferred_lft forever
    inet6 2804:7f1:2080:4d2b:5054:ff:feec:8d3d/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 86381sec preferred_lft 43181sec
    inet6 fe80::5054:ff:feec:8d3d/64 scope link 
       valid_lft forever preferred_lft forever
3: enp6s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 52:54:00:22:65:9a brd ff:ff:ff:ff:ff:ff
    inet 10.50.11.227/24 brd 10.50.11.255 scope global dynamic enp6s0
       valid_lft 2163sec preferred_lft 2163sec
    inet6 fe80::5054:ff:fe22:659a/64 scope link 
       valid_lft forever preferred_lft forever

```
Open _/etc/netplan/50-cloud-init.yaml_ in _VM1 - EPC_ and check with this configuration

```
network:
    ethernets:
        enp6s0:
            addresses: [192.168.15.14/24]
            gateway4: 192.168.15.1
            dhcp4: false
            nameservers:
                addresses: [8.8.8.8,8.8.4.4]
        enp1s0:
             addresses: [10.50.11.133/24]
             gateway4: 10.50.11.1
             dhcp4: false
             nameservers:
                addresses: [8.8.8.8,8.8.4.4]
    version: 2

```
# 2. EPC Image Setup #

## 2.1. Build Stage ##

This stage is similar to the following chapters:

- [HSS Installation](https://github.com/OPENAIRINTERFACE/openair-cn/wiki/OpenAirSoftwareSupport#install-hss)
- [MME Installation](https://github.com/OPENAIRINTERFACE/openair-cn/wiki/OpenAirSoftwareSupport#install-mme)
- [SPGW-CUPS Installation](https://github.com/OPENAIRINTERFACE/openair-cn-cups/wiki/OpenAirSoftwareSupport#install-spgw-u)

Nothing particular at this stage.

At the time of writing, the following tags were used:

```bash
cd
git clone https://github.com/OPENAIRINTERFACE/openair-cn.git
cd openair-cn
git checkout 2020.w15
cd
git clone https://github.com/OPENAIRINTERFACE/openair-cn-cups.git
cd openair-cn-cup
git checkout v1.0.0
```
