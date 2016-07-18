# Trillian - Build Nested CloudStack Environments

**Trillian makes use of a 'parent' CloudStack' environment which is used to build and host virtualised nested CloudStack environments.**

Trillian leverages VMware ESXi's ability to run nested virtual hypervisors as well it's ability to run trunked VLANs. 

Trillian uses Ansible2 to create environment configuration files and deploy those environments. The user simply runs 2 command line statements to go from 0 to a running cloudstack environment with multiple hosts. 

```bash
ansible-playbook generate-cloudconfig.yml --extra-vars "env_name=vsphere55-test mgmt=1 db=0 hvtype=v hv=2 esxi_template='ESXi 5.5 U3' vc_template='vCenter 5.5 U3' env_accounts=all pri=1 sec=1" -i localhost
ansible-playbook deployvms.yml -i ./hosts_vsphere55-test

ansible-playbook generate-cloudconfig.yml --extra-vars "env_name=xs65pga mgmt=1 db=0 hvtype=x hv=2 xenserver_template='XenServer 6.5 SP1' env_accounts=all pri=1 sec=1" -i localhost
ansible-playbook deployvms.yml -i ./hosts_xs65pga 
````

Ultimately a wrapper will run these steps & then run specified Marvin tests against these environments
Initially Jenkins post build tasks will run the individual tasks and pass variables

See [[ToDo|ToDo]] for Work In Progress and TODOs
