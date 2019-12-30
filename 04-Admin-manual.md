## Disable users from login to CIDE
In order to deny a user to login into CIDE App, it needs to be disabled / deleted from the BIFISIC Geoserver instance, which is used as authentification and authorization service for CIDE applications. 

In this how-to we will disable user `klimeto_to`, which has assigned role `ROLE_CIDE_IGOK`.

1. If you on external network you need to login into VPN using the FortiClient VPN provider (Server name and address can be provided by the HAOP AZO IT stuff). If you within the corporate network you may skip this step.

2. Create an ssh tunnel to the machine where the BIFISIC and CIDE applications are deployed. 
from windows cmd:
```cmd
C:\Program Files (x86)\WinSCP\PuTTY>plink.exe -N -L 9091:127.0.0.1:8082 root@192.168.1.226
Using username "root".
root@192.168.1.226's password:
```

3. Navigate from your workstation browser to Geoserver web admin console and log in:
```url
http://127.0.0.1:9091/geoserver/web
```

4. After login navigate to users page:
```url
http://127.0.0.1:9091/geoserver/web/wicket/bookmarkable/org.geoserver.security.web.UserGroupRoleServicesPage?5
```

5. Search for `klimeto_to` username and disable it.

![search_user](https://user-images.githubusercontent.com/7523262/71584343-788af600-2b12-11ea-9f2c-163f467d9390.png)

![disable_user](https://user-images.githubusercontent.com/7523262/71584413-bdaf2800-2b12-11ea-9468-2b1a2645a246.png)

6. Try to login with `klimeto_to` from CIDE APP. 

You will get error message saying 401 Unauthorized

![login_disabled](https://user-images.githubusercontent.com/7523262/71584492-0f57b280-2b13-11ea-992f-a3c0bf9920e1.png)

7. Try to reenable user in geoserver and login to CIDE again.

You will successfully login to CIDE

![login_enabled](https://user-images.githubusercontent.com/7523262/71584615-a4f34200-2b13-11ea-85d6-114b3d13f8de.png) 