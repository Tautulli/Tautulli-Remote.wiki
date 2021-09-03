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

#### <a name="notification_issues">My notifications aren't working</a>
There are two common types of notification issues you may be running into.
##### <a name="notification_encryption_issue">Notifications are a generic 'Tautulli Notification'</a>

![encrypted_notification](images/encrypted_notification.jpg)

This indicates that Tautulli is sending the notifications encrypted but Tautulli Remote is unable to decrypt them. It is likely you still have the old Tautulli Remote configured in Tautulli. Both versions of Tautulli Remote will show up as distinct `Registered Devices`.

1. Switch the device in the `Notification Agent` over to the new device.

![notification_device](images/notification_device.jpg)

2. Make sure to remove the old app from `Registered Devices` to avoid possible future issues.

##### <a name="notification_missing_issue">Notifications are not showing up on the device</a>
1. Make sure you setup a `Tautulli Remote Android App` Notification Agent setup in Tautulli under Settings > Notification Agents
2. Verify communication to onesignal.com is not blocked upstream of your Tautulli server (eg. Pi-hole)
3. Verify communication to onesignal.com from Tautulli Remote, communication issues can be [seen on the Settings page](https://github.com/Tautulli/Tautulli-Remote/wiki/OneSignal#communication_issues)
4. Check the Tautulli logs to make sure you see logs confirming `Tautulli Remote Android App notification sent`

If you continue to have issues reach out through a [support method](https://tautulli.com/#support) for additional assistance.

#### <a name="ios_tracking_disabled">Consent to OneSignal Data Privacy is disabled for iOS</a>
In order to consent to the OneSignal Data Privacy Tautulli Remote requires Notification and Tracking permissions. If you have declined either of these permissions you will need to accept them.

If you have disabled the ability for any app to request to track under iOS settings you will need to allow that. Afterwards, you may need to reinstall the app for it to prompt for the tracking permission.
