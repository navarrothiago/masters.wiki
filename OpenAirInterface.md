In the official repository, you find an [exemple of full deployment of the OpenAirInterface System](https://github.com/OPENAIRINTERFACE/openair-cn/wiki/Full-Deployment-of-OAI-system). Here you are going to find another one.

All the following text is based on the openAirInterface official documentation available in
* [openair-cn](https://github.com/OPENAIRINTERFACE/openair-cn/wiki/)
* [openair-cn-cups](https://github.com/OPENAIRINTERFACE/openair-cn-cups/wiki/)
* [openairinterface5g](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/)

# Table Of Contents

- [LTE Test Environment](#lte-test-environment)
  * [Hardware](#hardware)
  * [Other Devices](#other-devices)
  * [Software](#software)
  * [Host1 - Create Virtual Machine on Manjaro](#host1---create-virtual-machine-on-manjaro)
  * [Host1 - Install Packages](#host1---install-packages)
  * [Host2 - Install Kernel Low-Latency](#host2---install-kernel-low-latency)
    + [Host2 - Power Management](#host2---power-management)
    + [Host2 - Disable  CPU Frenquency scaling](#host2---disable--cpu-frenquency-scaling)
  * [VM1 - Install Packages](#vm1---install-packages)
  * [VM1 - Network Setup](#vm1---network-setup)
    + [Netplan configuration](#netplan-configuration)
  * [VM1 - Host2 - Enable SSH](#vm1---host2---enable-ssh)
- [VM1 - Install HSS](#vm1---install-hss)
  * [VM1 - Clone EPC Repository](#vm1---clone-epc-repository)
  * [VM1 - Checkout Realeases](#vm1---checkout-realeases)
  * [VM1 -  Add Key](#vm1----add-key)
  * [VM1 -  Build Cassandra](#vm1----build-cassandra)
  * [VM1 -  Configure Cassandra](#vm1----configure-cassandra)
  * [VM1 - Install HSS Software Dependancies](#vm1---install-hss-software-dependancies)
  * [VM1 - Build HSS](#vm1---build-hss)
  * [VM1 - Create HSS configuration files](#vm1---create-hss-configuration-files)
- [VM1 - Install MME](#vm1---install-mme)
  * [VM1 - Install MME software dependencies](#vm1---install-mme-software-dependencies)
  * [VM1 - Build MME](#vm1---build-mme)
  * [VM1 - Create MME configuration files](#vm1---create-mme-configuration-files)
- [VM1 - Install SPGW-U](#vm1---install-spgw-u)
  * [VM1 - Install SPGW-U software dependencies](#vm1---install-spgw-u-software-dependencies)
  * [Build SPGW-U](#build-spgw-u)
  * [VM1 - Create SPGW-U configuration files](#vm1---create-spgw-u-configuration-files)
- [VM1 - Install SPGW-C](#vm1---install-spgw-c)
  * [VM1 - Create SPGW-C configuration files](#vm1---create-spgw-c-configuration-files)
- [Host2 - Install eNB](#host2---install-enb)
  * [Host2 - Checkout Realase](#host2---checkout-realase)
  * [Host2 - Build eNB](#host2---build-enb)
  * [Host2 - Create configuration file for eNB](#host2---create-configuration-file-for-enb)
- [Execution Of OAI System](#execution-of-oai-system)
  * [Tmux scripts](#tmux-scripts)
    + [Running Process Step-by-Step](#running-process-step-by-step)
  * [Run EPC Components](#run-epc-components)
  * [Run eNB Component](#run-enb-component)
  * [Check UE Attach](#check-ue-attach)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# LTE Test Environment

<a name="fig-experimental-env"></a>![Experimental-environment](https://media.githubusercontent.com/media/navarrothiago/masters/master/imgs/experimental-environment.png)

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


## Host1 - Create Virtual Machine on Manjaro 

1. [Install KVM/QEMU on Manjaro](https://www.fosslinux.com/2484/how-to-install-virtual-machine-manager-kvm-in-manjaro-and-arch-linux.htm)
1. [Download Ubuntu Server v18.04](http://releases.ubuntu.com/18.04.4/ubuntu-18.04.4-live-server-amd64.iso)

Now, it is possible to create the virtual machine using KVM. You can use a GUI like Virtual Machine Manager or CLI with QEMU API, for instance. See [here](https://help.ubuntu.com/community/KVM/VirtManager) how to create a virtual machine with ubuntu operating system. Guest hardware information (e.g. number of core, memory) see [here](#hwHost1).

Check if the there is a connection configuratation as described below.
![vmm-connection](https://github.com/navarrothiago/masters/blob/master/imgs/vmm-connection-details.png)

Besides, check if the you there is an adicional NIC and configured correctly, as described below.
![nic1](https://github.com/navarrothiago/masters/blob/master/imgs/vmm-nic1.png)
![nic2](https://github.com/navarrothiago/masters/blob/master/imgs/vmm-nic2.png)

## Host1 - Install Packages

```
sudo pacman -S tmux wine
```

The wine is used with Text Analysis Tool. This tool is very useful to log analysis. It is possible to create filters with colours and enabled them easily. For more information, see the [official website](https://textanalysistool.github.io/). 

## Host2 - Install Kernel Low-Latency

```
sudo apt install linux-image-lowlatency linux-headers-lowlatency
```
For more information, see [here](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/OpenAirKernelMainSetup#ubuntu-1604-ltslinux-kernel-version-48-or-higher)

### Host2 - Power Management

```
sudo vim /etc/default/grub
```

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_pstate=disable processor.max_cstate=1 intel_idle.max_cstate=0 idle=poll"
```

For more information, see [here](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/OpenAirKernelMainSetup#power-management)

### Host2 - Disable  CPU Frenquency scaling

For more information, see [here](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/OpenAirKernelMainSetup#disable-cpu-frequency-scaling)

## VM1 - Install Packages  

In guest, open terminal.

```
sudo apt update
sudo apt upgrade -y
sudo apt install openssh-server git curl vim tmux
```


## VM1 - Network Setup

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



## VM1 - Host2 - Enable SSH

Generate ssh keys
```
ssh-keygen -t dsa
```
Enable password authentication

In /etc/ssh/sshd_config set
```
PasswordAuthentication yes 
```

# VM1 - Install HSS

Then you can also copy your ssh public key in the VM...

## VM1 - Clone EPC Repository


```
cd ~
git clone https://github.com/OPENAIRINTERFACE/openair-cn.git
git clone https://github.com/OPENAIRINTERFACE/openair-cn-cups.git
...
```

## VM1 - Checkout Realeases

```
cd ~/openair-cn
# HotFix in 2020.w13
git checkout 2020.w13 

cd ~/openair-cn-cups
git checkout v1.0.0

```

## VM1 -  Add Key

You must trust the key below in order to have success.

```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys A278B781FE4B2BDA
```

## VM1 -  Build Cassandra

**Fix cassandra repository (bug fix - 2020.w13)**
```
cd ~/openair-cn/scripts/
sed -i 's+https://www.apache.org/dist/cassandra/KEYS+https://downloads.apache.org/cassandra/KEYS+g' ~/openair-cn/build/tools/build_helper.cassandra 
```

**BGN - This part of the wiki is not working due to the java's and cassandra url.**

```
cd ~/openair-cn/scripts/; \
./build_cassandra --check-installed-software --force
...
Processing triggers for libgdk-pixbuf2.0-0:amd64 (2.36.11-2) ...
Cassandra installation successful
'/home/ubuntu/openair-cn/etc/cassandra.conf' -> '/usr/local/etc/oai/cassandra.conf'
Cassandra has been installed successfully.
ubuntu@test-install-openair-cn:~/openair-cn/scripts$ 
```

~~Set the JRE version 8 as default~~
```
sudo service cassandra stop
sudo update-alternatives --config java
# select jre version 8
... 
sudo service cassandra start
```
The message below is shown during the execution of https://github.com/OPENAIRINTERFACE/openair-cn/wiki/OpenAirSoftwareSupport#install-hss, it seems to be missing oracle-java8-installer and there is no valid OpenPGP data and a invalid url (http://www.apache.org/dist/cassandra/debian) was provided.

```
Package oracle-java8-installer is not available, but is referred to by another package.
This may mean that the package is missing, has been obsoleted, or
is only available from another source

E: Package 'oracle-java8-installer' has no installation candidate
deb http://www.apache.org/dist/cassandra/debian 21x main
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   227  100   227    0     0    378      0 --:--:-- --:--:-- --:--:--   377
gpg: no valid OpenPGP data found.
```

**END - This part of the wiki is not working due to the java's and cassandra url.**

Verify that Cassandra is installed and running with
```
nodetool status
```
The output
```
Datacenter: datacenter1
=======================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address    Load       Tokens  Owns (effective)  Host ID                               Rack
UN  127.0.0.1  87.6 KB   256     100.0%            8103ad97-42a5-4f52-8de9-33945a2f9110  rack1

```

**TODO: put in Troubleshoot**

## VM1 -  Configure Cassandra
Stop Cassandra and cleanup the log files before modifying the configuration

```
sudo service cassandra stop
sudo rm -rf /var/lib/cassandra/data/system/*
sudo rm -rf /var/lib/cassandra/commitlog/*
sudo rm -rf /var/lib/cassandra/data/system_traces/*
sudo rm -rf /var/lib/cassandra/saved_caches/*
```

Update the Cassandra configuration **if needed** (default configuration set **1 cassandra node listening on localhost**)
Update **/etc/cassandra/cassandra.yaml** as indicated below. The <Cassandra_Server_IP> address should be the IP
address of the Cassandra server that the HSS will use to connect to Cassandra. The "..." below indicate configuration lines between values that need to be modified.
```
...
cluster_name: "HSS Cluster"
...
# OAI Note: no to change Cassandra_Server_IP that is already 127.0.0.1
seed_provider:
- class_name: org.apache.cassandra.locator.SimpleSeedProvider
- seeds: "<Cassandra_Server_IP>"
...
listen_address: <Cassandra_Server_IP>
...
rpc_address: <Cassandra_Server_IP>
...
# OAI Note: seems to be this option that is working ()
# endpoint_snitch: SimpleSnitch
endpoint_snitch: GossipingPropertyFileSnitch
```
**Start Cassandra service**

```
sudo service cassandra start
```
**Check cassandra service status**
```
sudo systemctl status cassandra
```

```
● cassandra.service - LSB: distributed storage system for structured data
   Loaded: loaded (/etc/init.d/cassandra; generated)
   Active: active (running) since Thu 2019-05-23 10:26:51 UTC; 1h 54min ago
     Docs: man:systemd-sysv-generator(8)
    Tasks: 61 (limit: 4704)
   CGroup: /system.slice/cassandra.service
           └─23863 java -ea -javaagent:/usr/share/cassandra/lib/jamm-0.3.0.jar -XX:+CMSClassUnloadingEnabled -XX:+UseThreadPri

May 23 10:26:51 test-install-openair-cn systemd[1]: Starting LSB: distributed storage system for structured data...
May 23 10:26:51 test-install-openair-cn systemd[1]: Started LSB: distributed storage system for structured data.
```

## VM1 - Install HSS Software Dependancies

```
cd ~/openair-cn/scripts; \
./build_hss_rel14 --check-installed-software --force
...
# OAI Note: Takes some time...
```
Output is:
```
...
-- Installing: /usr/local/lib/cmake/pistache/PistacheConfig.cmake
~/openair-cn/scripts
HSS software installation successful
HSS not compiled, to compile it, re-run build_hss without -i option 
```

## VM1 - Build HSS

```
cd ~/openair-cn/scripts; \
./build_hss_rel14 --clean
```

Output is:

```
mkdir: created directory '/home/ubuntu/openair-cn/scripts/../build/hss_rel14/build'
~/openair-cn/build/hss_rel14/util ~/openair-cn/scripts
...
 g++  -g -pthread -std=c++11  -I ../../src/hss_rel14/include -I ../../src/hss_rel14/util/include -I ../../build/hss_rel14/../git_submodules/rapidjson/include -I /usr/local/include/freeDiameter -I ../../src/hss_rel14/hsssec/include -I /usr/local/include -MMD -c -o ../../build/hss_rel14/build/s6t_impl.o ../../src/hss_rel14/src/s6t_impl.cpp
 Linking...
 g++  -g -pthread -lpthread -Wl,-rpath,/usr/local/lib/x86_64-linux-gnu:/usr/local/lib ../../build/hss_rel14/build/s6t.o ../../build/hss_rel14/build/s6as6d_impl.o ../../build/hss_rel14/build/dataaccess.o ../../build/hss_rel14/build/s6as6d.o ../../build/hss_rel14/build/options.o ../../build/hss_rel14/build/s6c_impl.o ../../build/hss_rel14/build/fdhss.o ../../build/hss_rel14/build/s6c.o ../../build/hss_rel14/build/main.o ../../build/hss_rel14/build/util.o ../../build/hss_rel14/build/resthandler.o ../../build/hss_rel14/build/s6t_impl.o -o ../../build/hss_rel14/bin/hss ../../build/hss_rel14/util/lib/libc3po.a ../../build/hss_rel14/hsssec/lib/libhsssec.a /usr/local/lib/libpistache.a /usr/local/lib/libfdcore.so /usr/local/lib/libfdproto.so -L/usr/local/lib/x86_64-linux-gnu -lcassandra -lrt -lnettle -lgmp 
'/home/ubuntu/openair-cn/build/hss_rel14/bin/hss' -> '/usr/local/bin/oai_hss'
oai_hss installed

```

## VM1 - Create HSS configuration files
See again the test environment configuration [here](#fig-experimental-env)

```
cd ~/openair-cn/scripts

MY_REALM='openairinterface.org'
# prompt has been removed for easier Ctrl+C Ctrl+V
# cd $OPENAIRCN_DIR/scripts

openssl rand -out $HOME/.rnd 128

PREFIX='/usr/local/etc/oai'
sudo mkdir -p $PREFIX
sudo chmod 777 $PREFIX
sudo mkdir  $PREFIX/freeDiameter
sudo chmod 777 $PREFIX/freeDiameter

# freeDiameter configuration files
sudo cp ../etc/acl.conf ../etc/hss_rel14_fd.conf $PREFIX/freeDiameter
sudo chmod 666 $PREFIX/freeDiameter/acl.conf $PREFIX/freeDiameter/hss_rel14_fd.conf

# HSS configuration files
sudo cp ../etc/hss_rel14.conf ../etc/hss_rel14.json $PREFIX
sudo chmod 666 $PREFIX/hss_rel14.conf $PREFIX/hss_rel14.json

declare -A HSS_CONF
HSS_CONF[@PREFIX@]=$PREFIX
HSS_CONF[@REALM@]=$MY_REALM
HSS_CONF[@HSS_FQDN@]="hss.${HSS_CONF[@REALM@]}"
HSS_CONF[@cassandra_Server_IP@]='127.0.0.1' 
HSS_CONF[@cassandra_IP@]='127.0.0.1' # TODO harmonize these 2
HSS_CONF[@OP_KEY@]='07AF65295F9419D7CB45FDDE716AAD26'
HSS_CONF[@ROAMING_ALLOWED@]='true'

for K in "${!HSS_CONF[@]}"; do 
  egrep -lRZ "$K" $PREFIX | xargs -0 -l sed -i -e "s|$K|${HSS_CONF[$K]}|g"
done

### freeDiameter certificate
../src/hss_rel14/bin/make_certs.sh hss ${HSS_CONF[@REALM@]} $PREFIX

# Finally customize the listen address of FD server (if necessary because FD binds by default on available interfaces)
# set in $PREFIX/freeDiameter/hss_rel14_fd.conf and uncomment the following line
sudo sed -i -e 's/#ListenOn/ListenOn/g' $PREFIX/freeDiameter/hss_rel14_fd.conf 
```
You can ignore the erros for while on the execution of _make_certs.sh_

```
Can't open ./demoCA/index.txt.attr for reading, No such file or directory
140137160171968:error:02001002:system library:fopen:No such file or directory:../crypto/bio/bss_file.c:72:fopen('./demoCA/index.txt.attr','r')
140137160171968:error:2006D080:BIO routines:BIO_new_file:no such file:../crypto/bio/bss_file.c:79:
```
# VM1 - Install MME

## VM1 - Install MME software dependencies

```
cd ~/openair-cn/scripts; \
./build_mme --check-installed-software --force
```

Output is
```
...
Processing triggers for mime-support (3.60ubuntu1) ...
Setting up unzip (6.0-21ubuntu1) ...
Processing triggers for man-db (2.8.3-2ubuntu0.1) ...
sh: 0: getcwd() failed: No such file or directory
MME software installation successful
MME not compiled, to compile it, re-run build_mme without -i option
```

## VM1 - Build MME 

```
cd ~/openair-cn/scripts; \
./build_mme --clean
```
Ouput is
```
Clean the build generated files (build from scratch)
mkdir: created directory 'build'
Build type is Debug
Architecture is x86_64
git found: /usr/bin/git
NETTLE VERSION_INSTALLED  = 3.4
NETTLE_VERSION_MAJOR = 3
NETTLE_VERSION_MINOR = 4
Compilation log for /home/ubuntu/openair-cn/build/mme/build/mme is here: /home/ubuntu/openair-cn/build/log/mme.txt
mme compiled
'/home/ubuntu/openair-cn/build/mme/build/mme' -> '/usr/local/bin/mme'
mme installed
```

## VM1 - Create MME configuration files

See again the test environment configuration [here](#fig-experimental-env)

```
PREFIX='/usr/local/etc/oai'
IFACE_LOCAL='enp1s0'
MY_REALM='openairinterface.org'
IP_LOCAL='192.168.15.14/24'
IP_S10='192.168.15.19/24'
cd ~/openair-cn/scripts

O script pode ser executado, gerando os arquivos de configuração do MME.
sudo ifconfig $IFACE_LOCAL:m11 172.16.1.102 up
sudo ifconfig $IFACE_LOCAL:m10 192.168.15.19 up
 
INSTANCE=1
cp ../etc/mme_fd.sprint.conf  $PREFIX/freeDiameter/mme_fd.conf
cp ../etc/mme.conf  $PREFIX
declare -A MME_CONF
 
MME_CONF[@MME_S6A_IP_ADDR@]="127.0.0.11"
MME_CONF[@INSTANCE@]=$INSTANCE
MME_CONF[@PREFIX@]=$PREFIX
MME_CONF[@REALM@]=$MY_REALM
MME_CONF[@PID_DIRECTORY@]='/var/run'
MME_CONF[@MME_FQDN@]="mme.${MME_CONF[@REALM@]}"
MME_CONF[@HSS_HOSTNAME@]='hss'
MME_CONF[@HSS_FQDN@]="${MME_CONF[@HSS_HOSTNAME@]}.${MME_CONF[@REALM@]}"
MME_CONF[@HSS_IP_ADDR@]=127.0.0.1
 
MME_CONF[@MCC@]='724'
MME_CONF[@MNC@]='99'
MME_CONF[@MME_GID@]='32768'
MME_CONF[@MME_CODE@]='3'
MME_CONF[@TAC_0@]='1'
MME_CONF[@TAC_1@]='1'
MME_CONF[@TAC_2@]='1'
 
MME_CONF[@MME_INTERFACE_NAME_FOR_S1_MME@]="$IFACE_LOCAL"
MME_CONF[@MME_IPV4_ADDRESS_FOR_S1_MME@]="$IP_LOCAL"
MME_CONF[@MME_INTERFACE_NAME_FOR_S11@]="${IFACE_LOCAL}:m11"
MME_CONF[@MME_IPV4_ADDRESS_FOR_S11@]='172.16.1.102/24'
MME_CONF[@MME_INTERFACE_NAME_FOR_S10@]="${IFACE_LOCAL}:m10"
MME_CONF[@MME_IPV4_ADDRESS_FOR_S10@]="$IP_S10"
MME_CONF[@OUTPUT@]='CONSOLE'
MME_CONF[@SGW_IPV4_ADDRESS_FOR_S11_TEST_0@]='172.16.1.104/24'
MME_CONF[@SGW_IPV4_ADDRESS_FOR_S11_0@]='172.16.1.104/24'
MME_CONF[@PEER_MME_IPV4_ADDRESS_FOR_S10_0@]='0.0.0.0/24'
MME_CONF[@PEER_MME_IPV4_ADDRESS_FOR_S10_1@]='0.0.0.0/24'

TAC_SGW_TEST='7'
tmph=`echo "$TAC_SGW_TEST / 256" | bc`
tmpl=`echo "$TAC_SGW_TEST % 256" | bc`
MME_CONF[@TAC-LB_SGW_TEST_0@]=`printf "%02x\n" $tmpl`
MME_CONF[@TAC-HB_SGW_TEST_0@]=`printf "%02x\n" $tmph`
MME_CONF[@MCC_SGW_0@]=${MME_CONF[@MCC@]}
MME_CONF[@MNC3_SGW_0@]=`printf "%03d\n" $(echo ${MME_CONF[@MNC@]} | sed 's/^0*//')`
TAC_SGW_0='1'
tmph=`echo "$TAC_SGW_0 / 256" | bc`
tmpl=`echo "$TAC_SGW_0 % 256" | bc`
MME_CONF[@TAC-LB_SGW_0@]=`printf "%02x\n" $tmpl`
MME_CONF[@TAC-HB_SGW_0@]=`printf "%02x\n" $tmph`
MME_CONF[@MCC_MME_0@]=${MME_CONF[@MCC@]}
MME_CONF[@MNC3_MME_0@]=`printf "%03d\n" $(echo ${MME_CONF[@MNC@]} | sed 's/^0*//')`
TAC_MME_0='1'
tmph=`echo "$TAC_MME_0 / 256" | bc`
tmpl=`echo "$TAC_MME_0 % 256" | bc`
MME_CONF[@TAC-LB_MME_0@]=`printf "%02x\n" $tmpl`
MME_CONF[@TAC-HB_MME_0@]=`printf "%02x\n" $tmph`
MME_CONF[@MCC_MME_1@]=${MME_CONF[@MCC@]}
MME_CONF[@MNC3_MME_1@]=`printf "%03d\n" $(echo ${MME_CONF[@MNC@]} | sed 's/^0*//')`
TAC_MME_1='1'
tmph=`echo "$TAC_MME_1 / 256" | bc`
tmpl=`echo "$TAC_MME_1 % 256" | bc`
MME_CONF[@TAC-LB_MME_1@]=`printf "%02x\n" $tmpl`
MME_CONF[@TAC-HB_MME_1@]=`printf "%02x\n" $tmph`
for K in "${!MME_CONF[@]}"; do    egrep -lRZ "$K" $PREFIX | xargs -0 -l sed -i -e "s|$K|${MME_CONF[$K]}|g";   ret=$?;[[ ret -ne 0 ]] && echo "Tried to replace $K with ${MME_CONF[$K]}"; done
sudo ./check_mme_s6a_certificate $PREFIX/freeDiameter mme.${MME_CONF[@REALM@]}
```
**Configure with the correct parameters in /usr/local/etc/oai/mme.conf**
```
NETWORK_INTERFACES :
    {
        MME_INTERFACE_NAME_FOR_S1_MME   = "enp6s0";    
        MME_IPV4_ADDRESS_FOR_S1_MME     = "192.168.15.14/24";
…
    }
```

# VM1 - Install SPGW-U

## VM1 - Install SPGW-U software dependencies

**The fmt must be dowloaded, otherwise you will find a error during build_spgwu!**

```
cd ~
git clone https://github.com/fmtlib/fmt.git && cd fmt
mkdir _build && cd _build
cmake ..
make -j$(nproc)
sudo make install
```

```
cd ~/openair-cn-cups/build/scripts; \
./build_spgwu -I -f
```

## Build SPGW-U

As a starting point, you can start with a Debug build, then you can change the build type
Check build types with './build_spgwu -h'

```
cd ~/openair-cn-cups/build/scripts; \
./build_spgwu -c -V -b Debug -j
```

Output is 

```
Clean the build generated files (build from scratch)
CMake build process verbose
Cleaning S/P-GW-U: generated configuration files, obj files, executable
mkdir: created directory 'build'
Build type is Debug
Architecture is x86_64
git found: /usr/bin/git
Compilation log for /home/ubuntu/openair-cn-cups/build/spgw_u/build/spgwu is here: /home/ubuntu/openair-cn-cups/build/log/spgwu.txt
Scanning dependencies of target 3GPP_COMMON_TYPES
[  2%] Building CXX object common/CMakeFiles/3GPP_COMMON_TYPES.dir/logger.cpp.o
...
[ 97%] Building CXX object CMakeFiles/spgwu.dir/home/ubuntu/openair-cn-cups/src/itti/itti_msg.cpp.o
[100%] Linking CXX executable spgwu
[100%] Built target spgwu
spgwu compiled
'/home/ubuntu/openair-cn-cups/build/spgw_u/build/spgwu' -> '/usr/local/bin/spgwu'
spgwu installed
```

## VM1 - Create SPGW-U configuration files

See again the test environment configuration [here](#fig-experimental-env)
```
IFACE_LOCAL=enp1s0
IFACE_NET=enp6s0

IP_S1U=192.168.15.18/24

cd ~/openair-cn-cups/build/scripts

# prompt has been removed for easier Ctrl+C Ctrl+V
sudo ip addr add 172.55.55.102/24 dev $IFACE_LOCAL label $IFACE_LOCAL:sxu # SPGW-U SXab interface
sudo ip addr add $IP_S1U dev $IFACE_LOCAL label $IFACE_LOCAL:s1u # SPGW-U S1U interface

INSTANCE=1
PREFIX='/usr/local/etc/oai'
sudo mkdir -m 0777 -p $PREFIX
cd ~/openair-cn-cups/build/scripts
cp ../../etc/spgw_u.conf  $PREFIX

declare -A SPGWU_CONF

SPGWU_CONF[@INSTANCE@]=$INSTANCE
SPGWU_CONF[@PREFIX@]=$PREFIX
SPGWU_CONF[@PID_DIRECTORY@]='/var/run'
SPGWU_CONF[@SGW_INTERFACE_NAME_FOR_S1U_S12_S4_UP@]="$IFACE_LOCAL"
SPGWU_CONF[@SGW_INTERFACE_NAME_FOR_SX@]="$IFACE_LOCAL:sxu"
SPGWU_CONF[@SGW_INTERFACE_NAME_FOR_SGI@]="$IFACE_NET"

for K in "${!SPGWU_CONF[@]}"; do 
  egrep -lRZ "$K" $PREFIX | xargs -0 -l sed -i -e "s|$K|${SPGWU_CONF[$K]}|g"
  ret=$?;[[ ret -ne 0 ]] && echo "Tried to replace $K with ${SPGWU_CONF[$K]}"
done
```

**Important:**

**Customize in $PREFIX/spgw_u.conf file the "SPGW-C_LIST" and "PDN_NETWORK_LIST" sections.**
```
SPGW-C_LIST = (
	 {IPV4_ADDRESS="172.55.55.101";}
);
```

# VM1 - Install SPGW-C

As a starting point, you can start with a Debug build, then you can change the build type
Check build types with './build_spgwc -h'

```
cd ~/openair-cn-cups/build/scripts; \
./build_spgwc -c -V -b Debug -j
```

Output is 

```
Clean the build generated files (build from scratch)
CMake build process verbose
Cleaning S/P-GW-C: generated configuration files, obj files, executable
mkdir: created directory 'build'
Build type is Debug
Architecture is x86_64
git found: /usr/bin/git
Compilation log for /home/ubuntu/openair-cn-cups/build/spgw_c/build/spgwc is here: /home/ubuntu/openair-cn-cups/build/log/spgwc.txt
Scanning dependencies of target 3GPP_COMMON_TYPES
[  2%] Building CXX object common/CMakeFiles/3GPP_COMMON_TYPES.dir/logger.cpp.o
Scanning dependencies of target PGWC
...
Scanning dependencies of target spgwc
[ 92%] Building CXX object CMakeFiles/spgwc.dir/home/ubuntu/openair-cn-cups/src/oai_spgwc/options.cpp.o
[ 92%] Building CXX object CMakeFiles/spgwc.dir/home/ubuntu/openair-cn-cups/src/oai_spgwc/main.cpp.o
[ 95%] Building CXX object CMakeFiles/spgwc.dir/home/ubuntu/openair-cn-cups/src/itti/itti.cpp.o
[ 97%] Building CXX object CMakeFiles/spgwc.dir/home/ubuntu/openair-cn-cups/src/itti/itti_msg.cpp.o
[100%] Linking CXX executable spgwc
[100%] Built target spgwc
spgwc compiled
'/home/ubuntu/openair-cn-cups/build/spgw_c/build/spgwc' -> '/usr/local/bin/spgwc'
spgwc installed
```

## VM1 - Create SPGW-C configuration files

See again the test environment configuration [here](#fig-experimental-env)

```
IFACE_LOCAL=enp1s0

cd ~/openair-cn-cups/build/scripts

# prompt has been removed for easier Ctrl+C Ctrl+V
sudo ip addr add 172.55.55.101 dev ens3 label $IFACE_LOCAL:sxc # SPGW-C SXab interface
sudo ip addr add 172.58.58.102 dev ens3 label $IFACE_LOCAL:s5c # SGW-C S5S8 interface
sudo ip addr add 172.58.58.101 dev ens3 label $IFACE_LOCAL:p5c # PGW-C S5S8 interface
sudo ip addr add 172.16.1.104 dev ens3 label $IFACE_LOCAL:s11 # SGW-C S11 interface

INSTANCE=1
PREFIX='/usr/local/etc/oai'
sudo mkdir -m 0777 -p $PREFIX
cp ../../etc/spgw_c.conf  $PREFIX

declare -A SPGWC_CONF

SPGWC_CONF[@INSTANCE@]=$INSTANCE
SPGWC_CONF[@PREFIX@]=$PREFIX
SPGWC_CONF[@PID_DIRECTORY@]='/var/run'
SPGWC_CONF[@SGW_INTERFACE_NAME_FOR_S11@]="$IFACE_LOCAL:s11"
SPGWC_CONF[@SGW_INTERFACE_NAME_FOR_S5_S8_CP@]="$IFACE_LOCAL:s5c"
SPGWC_CONF[@PGW_INTERFACE_NAME_FOR_S5_S8_CP@]="$IFACE_LOCAL:p5c"
SPGWC_CONF[@PGW_INTERFACE_NAME_FOR_SX@]="$IFACE_LOCAL:sxc"
SPGWC_CONF[@DEFAULT_DNS_IPV4_ADDRESS@]='8.8.8.8'
SPGWC_CONF[@DEFAULT_DNS_SEC_IPV4_ADDRESS@]='4.4.4.4'

for K in "${!SPGWC_CONF[@]}"; do 
  egrep -lRZ "$K" $PREFIX | xargs -0 -l sed -i -e "s|$K|${SPGWC_CONF[$K]}|g"
  ret=$?;[[ ret -ne 0 ]] && echo "Tried to replace $K with ${SPGWC_CONF[$K]}"
done
```

**IMPORTANT:**

**Customize in $PREFIX/spgw_c.conf file the "IP_ADDRESS_POOL" and "APN_LIST" sections.**

```
APN_LIST = (
      {APN_NI = "default.ng4T.com"; PDN_TYPE = "IPv4"; IPV4_POOL  = 0; IPV6_POOL = -1},
      {APN_NI = "apn1"; PDN_TYPE = "IPv4"; IPV4_POOL = 1; IPV6_POOL = ...
    );
```

# Host2 - Install eNB

## Host2 - Checkout Realase

```
sudo apt install git
git clone https://gitlab.eurecom.fr/oai/openairinterface5g.git
git checkout v1.2.1
```

## Host2 - Build eNB

```
cd openairinterface5g
source oaienv
cd cmake_targets
./build_oai -I -w USRP

```
```
./build_oai --eNB -c -w USRP
```

## Host2 - Create configuration file for eNB

Go to _~/openairinterface5g/ci-scripts/conf_files/enb.band25.conf_ and set the following parameters
```
eutra_band 28
downlink_frequency 763000000L
uplink_frequency_offset -55000000
mcc 724
mnc 99
mme_ip_address 192.168.15.14
ENB_IPV4_ADDRESS_FOR_S1_MME 192.168.15.7
ENB_IPV4_ADDRESS_FOR_S1U 192.168.15.7
```
After that, rename it 
```
mv ~/openairinterface5g/ci-scripts/conf_files/enb.band25.conf ~/openairinterface5g/ci-scripts/conf_files/enb.band28.conf
```

# Execution Of OAI System

The test environment was presented [here](#fig-experimental-env). The following steps will show how to run all EPC components and eNB.

## Tmux scripts
In order to run all the components that were installed and built in the previous steps, it was created two script in bash and tmux. The idea is to avoid wasting time in the process of starting up, running and copying the log to host1 for analyses. To sum up, these are the scripts features:

**Script _work-session.sh_**   
* Create a tmux session in local (Host1) machine 
    * Window0 pane0 - Start up de virtual environment
    * Window0 pane1 - Log in remote machine (Host2) 
    * Window1 pane0 - Open jupyter notebook server
    * Window2 pane0 - Open Text Analysis Tool window2 pane0

**Script _oai-session.sh_**
* Create a tmux session in remote machine  
    * Window0 pane0 - Insert user and mme data an in HSS database
    * Window0 pane0 - Create all virtual interface in VM1
* Run EPC components in window
     * Window0 pane0 - Run HSS 
     * Window0 pane1 - Run MME
     * Window0 pane2 - Run SPGW-C 
     * Window0 pane3 - Run SPGW-U
* Copy HSS, MME, SPGW-U and SPGW-C logs with timestamp when dettach tmux session

The scritps are availabe in https://github.com/navarrothiago/masters/scripts.

### Running Process Step-by-Step

Download the scripts above, open the Host1 terminal and run 

```
work-session.sh ubuntu18.04 192.168.15.14 navarro 192.168.15.7
```

where:
* ubuntu18.04 - virtual machine name
* 192.168.15.14 - VM1 IP 
* navarro - Host2 username
* 192.168.15.7 - Host2 IP 

## Run EPC Components

Create a new window in the tmux session that was opened (prefix + c)
```
oai-session.sh epc 192.168.15.14 22 epc enp1s0 enp6s0
```

where:
* epc - VM1 username
* 192.168.15.14 - VM1 IP
* 22 - ssh port
* enp1s0 - S1c interface
* enp6s0 - SGi interface

The figure below shows the _oai-session.sh_ script during its execution.

![oai-session-png](https://media.githubusercontent.com/media/navarrothiago/masters/master/imgs/oai-session.png)

## Run eNB Component

In local tmux session (Host1), execute in window0, pane1

```
cd ~/openairinterface5g/cmake_targets/lte_build_oai/build/
sudo -E ./lte-softmodem -O /work/openairinterface5g/ci-scripts/conf_files/enb.band28.tm1.25PRB.usrpb210.conf

```
The figure below shows the _work-session.sh_ script during its execution.
![work-session-png](https://media.githubusercontent.com/media/navarrothiago/masters/master/imgs/work-session.png)

## Check UE Attach

Open the epc tmux session and check if the UE is connected and attached.

```
002134 00580:818697 7FD656FFD700 DEBUG MME-AP src/mme_app/mme_app_statistics.c:0045      ======================================= STATISTICS ============================================

002135 00580:818738 7FD656FFD700 DEBUG MME-AP src/mme_app/mme_app_statistics.c:0046                     |   Current Status| Added since last display|  Removed since last display |
002136 00580:818749 7FD656FFD700 DEBUG MME-AP src/mme_app/mme_app_statistics.c:0048      Connected eNBs |          1      |              0              |             0               |
002137 00580:818758 7FD656FFD700 DEBUG MME-AP src/mme_app/mme_app_statistics.c:0050      Attached UEs   |          1      |              0              |             0               |
002138 00580:818767 7FD656FFD700 DEBUG MME-AP src/mme_app/mme_app_statistics.c:0052      Connected UEs  |          1      |              0              |             0               |
002139 00580:818775 7FD656FFD700 DEBUG MME-AP src/mme_app/mme_app_statistics.c:0054      Default Bearers|          0      |              0              |             0               |
002140 00580:818783 7FD656FFD700 DEBUG MME-AP src/mme_app/mme_app_statistics.c:0056      S1-U Bearers   |          0      |              0              |             0               |


```

