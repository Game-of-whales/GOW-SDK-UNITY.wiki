>It is available only for unity sdk 1.0.6
 
There is _Autosubscribe to notifications_ checkbox in the [[Game of Whales settings|Settings]]. When this checkbox is active, your app will be automatically subscribed to push notifications. 

If you don't want to subscribe automatically, you should uncheck _Autosubscribe to notifications_ option and use _SubscribeToNotifications()_ method in any place of your app to subscribe manually.

**For example:**
```C#
 public static void SubscribeToNotifications() {
   Controller.instance.SubscribeToNotifications();
  }

```

***

[[NEXT &rarr;|Purchases]]
 