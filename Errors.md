###Table of Contents
* [Unable to connect to PlexPy. Check server configuration or network connection](#unableconnect)
* [Connection to PlexPy failed: Possible invalid server settings](#invalidsetting)
* [Failed to authenticate with PlexPy or Plex](#failedauth)
* [Handshake Failed / Port 80 is set when HTTPS is enabled](#httpsportmismatch)

####<a name="unableconnect">Unable to connect to PlexPy. Check server configuration or network connection</a>
* Check that your Hostname or IP address is correct
* Make sure you have the correct port entered
* Make sure you currently have a Internet connection
* There may be an issue trying to reach your server. Try another Internet connection

####<a name="invalidsetting">Connection to PlexPy failed: Possible invalid server settings</a>
* Make sure if you are using port 443 that you enabled HTTPS/TLS

####<a name="failedauth">Failed to authenticate with PlexPy or Plex</a>
* Check your API key
* Make sure PlexPy is able to communicate with Plex

####<a name="httpsportmismatch">Handshake Failed / Port 80 is set when HTTPS is enabled</a>
* Make sure if you have HTTPS enabled you are not using port 80
