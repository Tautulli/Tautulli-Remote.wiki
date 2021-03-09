## Troubleshooting
#### <a name="unofficial_app">My device registered as 'Unknown or Unofficial App'</a>

![unofficial_app](images/unofficial_app.jpg)

When registering your device you may see an exclamation triangle icon indicating that your device is unknown to Tautulli and could be an unofficial app. This is a result of either Tautulli or Tautulli Remote being unable to communicate with OneSignal.

If the `OneSignal Deivce ID` in Tautulli is empty then you should verify Tautulli Remote is [registered with OneSignal](https://github.com/Tautulli/Tautulli-Remote/wiki/OneSignal#registering). Once registered to OneSignal, [re-register Tautulli Remote](https://github.com/Tautulli/Tautulli-Remote/wiki/Registering-a-Tautulli-server) with Tautulli.

![unofficial_app](images/device_settings_no_onesignal_id.jpg)

If there is a `OneSignal Device ID` in Tautulli then it is likely that Tautulli itself is unable to communicate with OneSignal. Verify nothing upstream (like Pi-hole) is blocking communication to `onesignal.com` and [re-register Tautulli Remote](https://github.com/Tautulli/Tautulli-Remote/wiki/Registering-a-Tautulli-server) with Tautulli.

#### <a name="qr_scan_isses">My QR code isn't scanning</a>
Make sure your QR code is on a white background. Dark mode settings in browsers may interfere with this. 

![qr_code_good_bad](images/qr_code_good_bad.jpg)
