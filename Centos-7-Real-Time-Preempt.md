* Hardware Components
* Software Components
* Software Configurations

## Hardware Components
* [HP Compaq 515](https://support.hp.com/cl-es/document/c02785143)

## Software Components
* [Centos 7 Minimal ISO](https://www.centos.org/download)
* [Linux Kernel 4.9.77](https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.9.77.tar.gz)
* [Preempt Real Time Patch 4.9.76-rt61](https://www.kernel.org/pub/linux/kernel/projects/rt/4.9/patch-4.9.76-rt61.patch.gz)

## Software Configurations
* Enable ethernet interface to start automatically.
```
vi /etc/sysconfig/network-scripts/ifcfg-eth0 
ONBOOT=yes
```
* Install and initialize ssh service.
```
yum install openssh openssh-server openssh-clients
chkconfig sshd on
service sshd start
```
* Configure plymouth to display the system load details.
```
plymouth-set-default-theme details
dracut -f
```
* Install EPEL and RPM Fusion repositories.
```
yum install epel-release
yum localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-7.noarch.rpm https://download1.rpmfusion.org/nonfree/el/rpmfusion-nonfree-release-7.noarch.rpm
```
* Update the System and reboot it.
```
yum -y update
reboot
```
* Install software necessary for the kernel compilation.
```
yum install kernel kernel-devel kernel-headers
yum install net-tools wget htop vim stress lm-sensors git
yum install make gcc gcc-c++ gcc-gnat gcc-gfortran perl
yum install patch ncurses ncurses-devel numactl numactl-devel
yum install openssl openssl-devel bc elfutils-libelf elfutils-libelf-devel
```