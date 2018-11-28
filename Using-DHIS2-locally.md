Setup a DHIS2 server following these instructions:

https://docs.dhis2.org/master/en/implementer/html/install_server_setup.html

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