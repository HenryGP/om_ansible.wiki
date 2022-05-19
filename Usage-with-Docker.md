# Table of contents
1. [Prerequisites](#prerequisites)
1. [Usage with Docker](#docker)
1. [Access to UIs](#ui-access)

## Prerequisites <a name="prerequisites"></a>
1. [Install Docker Compose](https://docs.docker.com/compose/install/)
1. (still untested!) If you are using a Mac M1 set the following environment variable in your `~/.profile` file and logout/login your user to apply the change:
   ```
   export DOCKER_DEFAULT_PLATFORM=linux/amd64  
   ```
1. Set "deprecatedCgroupv1": true in  "~/Library/Group Containers/group.com.docker/settings.json". The change will applied when docker desktop image is restarted.
1. **IMPORTANT!** Start the Docker UI and raise the memory limit to at least 8GB. This will avoid any issues with the Ops Manager server particularly. 
   - Click on the Docker icon at the topbar and select `Preferences`:

     ![](https://github.com/HenryGP/om_ansible/blob/master/files/docker_menu.png)
   - Select 'Advanced' and increase the memory limit to *at least* 8GB.

      ![](https://github.com/HenryGP/om_ansible/blob/master/files/docker_resources.png)
  - Click on 'Apply and restart'

## Usage with Docker <a name="docker"></a>
1. Navigate to the directory used for om_ansible, in this case `~/om_ansible`:
   ```
   cd ~/om_ansible
   ```
1. Choose the Ops Manager version to install, the Global Owner name and password and if you want to enable HTTPS:
   ```
   vim vars/om-install-vars.yaml
   ```
1. Build the images for creating the infrastructure:
   ```
   docker-compose build
   ```
1. Create the containers:
   ```
   docker-compose up -d
   ```
1. Provision containers by executing general Ansible task:
   ```
   docker-compose exec provisioner ansible-playbook /root/om_ansible.yaml
   ```
1. Check the container names by executing `docker ps`
1. ssh into an specific container:
   ```
   docker-compose exec <container_name> bash
   ```
1. Pause/resume environment:
   ```
   docker-compose [pause|unpause]
   ```
1. Destroy the containers:
   ``` 
   docker-compose down
   ```

## Access to UIs <a name="ui-access"></a>
- Ops Manager UI: http://localhost:8080
   - User: admin
   - Password: Password1!
- S3 minio UI: http://localhost:9000
   - Access key: minio
   - Secret key: miniostorage