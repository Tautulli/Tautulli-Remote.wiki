## Notifications
### Notification Data Privacy
Tautulli Remote uses the Tautulli Remote relay to handle delivery of notifications. The relay passes each notification to [Google Firebase Cloud Messaging](https://firebase.google.com/support/privacy), and on iOS to Apple's push notification service, which deliver it to your device.

With [encryption enabled](https://github.com/Tautulli/Tautulli/wiki/Frequently-Asked-Questions#notifications-pycryptodome) in Tautulli the contents of a notification are encrypted by your own Tautulli server before they leave your network, using a key derived from that server's device token. The relay cannot read them, it only forwards them. Without encryption the contents of the notifications are sent in plain text.

The relay keeps no device registry and stores no notification content. It records only a hashed identifier for your device and a count of the notifications sent to it. These counts are used to set a fair use daily limit in the future.

Once you accept, this device will register to receive notifications. Consent can later be revoked to stop notifications being delivered to this device.

### Consenting to Notification Data Privacy
If you have not consented to the Notification Data Privacy you will be presented with a banner on the settings page notifying you that you cannot receive notifications without consenting. In the banner there is a button that will take you to the privacy page where you can consent.

### <a name="registering">Registering for Notifications</a>
Once you consent to the Notification Data Privacy your device needs to register to receive notifications. A banner is displayed informing you to wait to register your server until this process is complete.

The banner will disappear once the device has successfully registered.

### <a name="communication_issues">Communication issues with the relay</a>
If your device is unable to communicate with relay.tautulliremote.com a banner will be displayed when opening the Settings page. This can happen if the address is blocked on your network, for example by a DNS filter such as Pi-hole.

This banner contains a button to run another check and will disappear once the device has verified it can communicate with the relay.

### <a name="server_version">Tautulli server version</a>
Notifications are delivered through the relay from Tautulli v2.18.0 onwards. A server running an older version cannot send notifications through the relay.

If one of your registered servers is running an older version a banner is displayed when opening the Settings page, naming the server that needs updating.

Older servers deliver notifications through OneSignal, which stops working on October 1st, 2026. Update Tautulli on that server to continue receiving notifications from it.

Nothing needs to be done in the app once the server has been updated. The next time you open the app it registers with the server again, the banner disappears, and notifications from it resume.
