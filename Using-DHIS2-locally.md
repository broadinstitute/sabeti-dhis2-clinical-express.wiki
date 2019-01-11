Setup a DHIS2 server following these instructions:

https://docs.dhis2.org/master/en/implementer/html/install_server_setup.html

The guide has a few errors though:

1) When creating the dhis user, the adduser command includes the option -s /bin/false, which results in the user not having a shell. To create it with the bash shell:

```
sudo useradd -d /home/dhis -m dhis -s /bin/bash
```

2) The manual asks to install tomcat 7, which is deprecated in recent versions of Ubuntu. Use tomcat 8.

3) When changing the owner of the tomcat-dhis folder, the user should be dhis, not test:

```
sudo chown -R dhis:dhis /home/dhis/tomcat-dhis/
```

4) The URL of the dhis WAR file is wrong, you can get the most up-to-date links from the [downloads page](https://www.dhis2.org/downloads)

For example, for 2.30:

```
wget https://s3-eu-west-1.amazonaws.com/releases.dhis2.org/2.30/dhis.war
```

If the installation process goes well, one should be able to launch the local server with:

```
sudo -u dhis /home/dhis/tomcat-dhis/bin/startup.sh
```

stop it with:

```
sudo -u dhis /home/dhis/tomcat-dhis/bin/shutdown.sh
``` 

and get the log with:

```
sudo tail -f /home/dhis/tomcat-dhis/logs/catalina.out
```

The default URL for the local server is:

http://localhost:8080 

Use the the appropriate port number, if changed in the ``` tomcat-dhis/conf/server.xml``` file.

## Running the DHIS2 server from a Virtual Machine

A possible development setup is to have Linux VM on VirtualBox running the DHIS2 server on a Windows host, and accessing the data from the host using DHIS2's API endpoints. This requires using [host-only](https://www.virtualbox.org/manual/ch06.html#network_hostonly) network adapter in the VM settings, as discussed [here](https://serverfault.com/a/136811) and setting the VM's IP address in the /etc/hosts file. With this, it would be possible to open the DHIS2 server from an internet browser on the host machine using the VM's hostname or IP address.