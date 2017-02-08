>It is available since unity sdk 1.0.6
 
There is _Autosubscribe to notifications_ checkbox in the [[Game of Whales settings|Settings]]. When this checkbox is active, your app will be automatically subscribed to push notifications. 

If you don't want to subscribe automatically, you should uncheck _Autosubscribe to notifications_ option and use _SubscribeToNotifications()_ method in any place of your app to subscribe manually.

**For example:**
```C#
 public static void SubscribeToNotifications() {
   Controller.instance.SubscribeToNotifications();
  }

```

If your app hasn't been subscribed to push notification yet, the players with iOS will see an alert with offer to subscribe. When player responses to it, the alert won't be shown again till player will reset his device to factory settings or till he will have your app as uninstalled during one or more days. (according to [Apple Technical Notes](https://developer.apple.com/library/content/technotes/tn2265/_index.html#//apple_ref/doc/uid/DTS40010376-CH1-TNTAG42), chapter _Resetting the Push Notifications Permissions Alert on iOS_)

 
***

[[NEXT &rarr;|Purchases]]
 