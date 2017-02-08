>It is available since unity sdk 1.0.6
 
There is _Autosubscribe to notifications_ checkbox in the [[Game of Whales settings|Settings]]. When this checkbox is active, your app will be automatically subscribed to push notifications. 

If you don't want to subscribe automatically, you should uncheck _Autosubscribe to notifications_ option and use _SubscribeToNotifications()_ method in any place of your app to subscribe manually.

**For example:**
```C#
 public static void SubscribeToNotifications() {
   Controller.instance.SubscribeToNotifications();
  }

```

If a player hasn’t yet approved to receive push notifications from your app, players on iOS will still be seeing an alert with a chance to subscribe. Once the player acts on it, this alert won’t be shown again until this player resets his/her device to the factory settings or the app is deleted from the device for more than one day (per [Apple documentation](https://developer.apple.com/library/content/technotes/tn2265/_index.html#//apple_ref/doc/uid/DTS40010376-CH1-TNTAG42), chapter _Resetting the Push Notifications Permissions Alert on iOS_)

 
***

[[NEXT &rarr;|Purchases]]
 