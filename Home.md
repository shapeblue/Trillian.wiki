# Trillian - Build Nested CloudStack Environments

**Trillian makes use a 'parent' CloudStack' environment which is used to build virtualised nested environments.**

Trillian leverages ESXi's ability to virtualise the VT-x features allowing the creation of VT-x enabled virtualised hosts

Trillian uses Ansible 2 to create environment configuration files and deploy those environments. The user can run 2 commandline statements and go from 0 to a running cloudstack environment with multiple hosts. 

```bash
ansible-playbook generate-cloudconfig.yml --extra-vars "env_name=vsphere55-test mgmt=1 db=0 hvtype=v hv=2 esxi_template='ESXi 5.5 U3' vc_template='vCenter 5.5 U3' env_accounts=all pri=1 sec=1" -i localhost
ansible-playbook deployvms.yml -i ./hosts_vsphere55-test

ansible-playbook generate-cloudconfig.yml --extra-vars "env_name=xs65pga mgmt=1 db=0 hvtype=x hv=2 xenserver_template='XenServer 6.5 SP1' env_accounts=all pri=1 sec=1" -i localhost
ansible-playbook deployvms.yml -i ./hosts_xs65pga 
````

Ultimately a wrapper will run these steps & then run specified Marvin tests against these environments
Initially Jenkins post build tasks will run the individual tasks and pass variables

See 'here' [[ToDo|ToDo]] for Work In Progress and TODOs
