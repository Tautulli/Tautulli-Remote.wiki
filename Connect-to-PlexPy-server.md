### Table of Contents
* [Manually Entering Settings](#manual)
* [Using the QR Code](#qr)

## <a name="manual">Manually Entering Settings</a>

#### HTTP Host

Enter the IP address of domain of your server here.

Example: `192.168.1.1` or `plexpy.domain.com` or `domain.com`.

#### HTTP Port

Enter the port you are using to access your PlexPy server here. If you normally access PlexPy in your browser without specifying a port then you will need to use 80 or 443 depending on if you are using HTTPS.

#### HTTP Root

If you are using reverse proxy without a subdomain add the path here.

Example: If you access PlexPy by going to `domain.com/plexpy` then you need to put `/plexpy` here.

#### Enable HTTPS

Enable this if PlexPy or your reverse prexy is setup to use a secure connection.

#### Server API Key

Enter your PlexPy API key (found in PlexPy under Settings > Access Control).

![manual_settings](https://github.com/wcomartin/PlexPy-Remote/wiki/images/updated_settings_small.png)

## <a name="qr">Using the QR Code (PlexPy V2 ONLY)</a>

If you are running PlexPy v2 you can use the QR Code feature to automatically add your Server Address and API Key.

* Make sure you are running v2 of PlexPy by going to `Settings > Help & Info`

![plexpy_version](https://github.com/wcomartin/PlexPy-Remote/wiki/images/plexpy_version.png)


* Load your QR code from the PlexPy settings.

![qr_code_setting](https://github.com/wcomartin/PlexPy-Remote/wiki/images/qr_code_setting.png)

__Note__: Make sure you use your public IP or domain name to load this QR code if you want to be able to use PlexPy Remote.... remotely.
