>It is available since unity sdk 1.0.6
 
There is _Autosubscribe to notifications_ checkbox in the [[Game of Whales settings|Settings]]. When this checkbox is active, your app will be automatically subscribed to push notifications. 

If you don't want to subscribe automatically, you should uncheck _Autosubscribe to notifications_ option and use _SubscribeToNotifications()_ method in any place of your app to subscribe manually.

**For example:**
```C#
 public static void SubscribeToNotifications() {
   Controller.instance.SubscribeToNotifications();
  }

```

If your app hasn't been subscribed to push notification yet, the players with iOS will see an offer to subscribe.

If player declines the offer four times, the offer will stop to send to this player. He can get it again only after reset his device's settings to factory settings.

 
***

[[NEXT &rarr;|Purchases]]
 