# Basic
To add or edit connection click corresponding item in list on left side of window.

![](https://pp.vk.me/c617924/v617924212/799c/H0AH91D-3t8.jpg)

Enter following information:
* Server (as url or ip)
* Port (if different)
* Username
* Password

Next settings are optional:
* Remote Path -- path to folder on remote server that will be considered as root
* Local Path -- path to folder on local machine where downloaded files will be stored
* Upload File on Save -- currently it's the only option to upload files
* Even If Disconnected -- this setting allows extension to temporary connect to server to upload saved file if that file was donwloaded from this server with this setting on or file is within project that connected to connection with this setting on.

**After edditing _every_ connection or creating new click apply button to save settings. Otherwise all changes will be lost.**

Click Cancel to close window. New connections will appear in dropdown list in small window.

## Even If Disconnected
Well, I think I need to explain.

Consider we have connection with this setting on. We download file from server via this connection. Then we disconnect from server or even restart Brackets. In case we restart Brackets -- we'll open this file from local machine. Then we save the file. Next step if this file is within project, that was crreated by extension after connection to server, the file will be uploaded even if we didn't connect to server.

So you can just download several files via different connections (with this option on) from different servers and then just save those files -- they will be uploaded properly.