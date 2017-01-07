###Table of Contents
* [Using the QR Code](#qr)
* [Manually Entering Settings](#manual)

##<a name="qr">Using the QR Code</a>

If you are running PlexPy v2 you can use the QR Code feature to automatically add your Server Address and API Key.

* Make sure you are running v2 of PlexPy by going to `Settings > Help & Info`

![plexpy_version](https://github.com/wcomartin/PlexPy-Remote/wiki/images/plexpy_version.png)


* Load your QR code from the PlexPy settings.

![qr_code_setting](https://github.com/wcomartin/PlexPy-Remote/wiki/images/qr_code_setting.png)

__Note__: Make sure you use your public IP or domain name to load this QR code if you want to be able to use PlexPy Remote.... remotely.

##<a name="manual">Manually Entering Settings</a>

###Sever Address

PlexPy Remote currently requires the full path for your server domain. This means if you access your server at `192.168.1.1` on port `8181` you will need to enter `http://192.168.1.1:8181` in PlexPy Remote.  
You may need to use `https://` for the protocol instead of `http://` if you are using SSL.  

![qr_code_setting](https://github.com/wcomartin/PlexPy-Remote/wiki/images/server_address_settings_thin.png)

__Note__: You do not need to add `:80` or `:443` if you are using those ports. Just make sure you have the correct protocol at the start.  
Example: `https://plexpy.domain.com:443` can just be entered as `https://plexpy.domain.com`.

###API Key

Just enter your API key and make sure there are no leading or trailing spaces.
