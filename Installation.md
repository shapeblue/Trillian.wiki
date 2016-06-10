This guide will split the installation of Trillian into two parts:
* The installation of the Ansible plays/roles which build the NESTED clouds
* The hard requirements of the PARENT CloudStack environment in which the NESTED environments are built.

### Installation of the Ansible plays/roles

Start with CentOS7 box - makes Python 2.7 easier
(this is based on core install so has everything required included)

    yum install git -y
    git clone https://github.com/shapeblue/Trillian
    sh ./Trillian/utils/install_ansible.sh

edit ./Trillian/Ansible/group_vars/all to match PARENT configuration


### Hard requirements of the PARENT CloudStack environment



