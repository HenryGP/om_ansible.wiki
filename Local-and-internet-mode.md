One of the most tedious steps in the provisioning is the download of the Ops Manager package. The time taken for this process to complete can be reduced significantly by enabling local mode.

When provisioning the Ops Manager server, Ansible by default will proceed to download the required _rpm_ package from the URL specified in the `om_download_url` parameter under the _vars_ directory.
If you have already downloaded a package, you can modify the [_vars/om-install-vars.yaml_](https://github.com/HenryGP/om_ansible/blob/master/vars/om-install-vars.yaml) and set the `local_mode` variable to `true`. 

**Ensure to rename the downloaded package to _mongodb-mms.rpm_ and place it in the _files_ directory.**