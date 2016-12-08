## Install NGINX on Windows

 Go to [NGINX webpage](https://www.nginx.com/resources/wiki/) for more information.

### Installation
Download the Official Win32 Binary. It is available at [official Windows binary](http://nginx.org/en/download.html).
```
cd c:\
unzip nginx-1.2.3.zip
ren nginx-1.2.3 nginx
start nginx
```

### Control
`nginx -s [ stop | quit | reopen | reload ]`

### Start NGINX
Start NGINX using the command `start nginx`. To verify that NGINX is running go to `http://127.0.0.1/`

![NGINX running](https://github.com/eislas/wiki/blob/master/images/nginx%20init%2001.png)

For starting NGINX with a specific configuration file use the following command. The `-t` parameter tells NGINX just to test the configuration file.

`start nginx [-t] -c filename`

### Examples
Run NGINX with a custom config file.

`start nginx -c ./conf/custom.nginx.conf`