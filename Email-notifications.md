A postfix mail transfer agent is installed on the `omserver` after provisioning. This uses the SMTP and listens on port 25. 

To check the e-mails being sent along with its relevant information check the `/var/spool/mail/mongodb-mms` file. For example below you can find an example e-mail alert for a Backup Daemon being down:
```
Organization: 
----------------------------------------

OPEN
Backup Daemon is down
omserver:/data/head/
Created: 2020/03/08 20:43 GMT

----------------------------------------
```