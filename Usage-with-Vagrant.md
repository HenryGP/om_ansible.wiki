# Table of contents
1. [Prerequisites](#prerequisites)
1. [Usage with Vagrant](#usage-vagrant)
1. [Access to UIs](#ui-access)

## Prerequisites <a name="prerequisites"></a>
1. [Download and install Virtual Box](https://www.virtualbox.org/wiki/Downloads)
1. [Install Vagrant](https://www.vagrantup.com/docs/installation/)
1. [Install Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)
   - Ensure to install a version greater or equal to 2.4

## Usage with Vagrant <a name="usage-vagrant"></a>
1. Navigate to the directory used for om_ansible, in this case `~/om_ansible`:
   ```
   cd ~/om_ansible
   ```
1. Create the Virtual Machines using vagrant:
   ```
   vagrant up
   ```
   - Optionally you can startup individual virtual machines:
     ```
     vagrant up opsmgr
     ```
1. Set the variable `vms` in _vars/om-install-vars.yaml_ to `true`.
1. Provision the started Virtual Machine:
   ```
   vagrant provision <vm_name>
   ```
1. ssh into the instance:
   ```
   vagrant ssh <vm_name>
   ```
1. Pause environment:
   ```
   vagrant suspend
   ```
1. Destroy environment:
   ```
   vagrant destroy
   ```
## Access to UIs <a name="ui-access"></a>
- Ops Manager UI: http://localhost:8080
   - User: admin
   - Password: Password1!
- S3 minio UI: http://localhost:9000
   - Access key: minio
   - Secret key: miniostorage