This is easy, allmost everything is made for you, remember that you need allready OpenVZ 7 or if you dont have migrate your CentOS7 installation to OpenVZ 7.

You can find the migration tool in this repository named centos2openvz.sh

### Minimum Requirements:
-Dual core processor
-2GB Ram
-KVM virtual server (better dedicated)
-10GB on / partition in ext4
-LVM in ext4 partition mounted on /vz
***


### To install
**wget https://raw.githubusercontent.com/taidos/hypervm-taidos/main/installer.sh; sh installer.sh --virtualization-type=openvz**

This for use the git clone command to get all the files in this repository, by doing that all the latest files and patches will be installed at the time you do it.
***
