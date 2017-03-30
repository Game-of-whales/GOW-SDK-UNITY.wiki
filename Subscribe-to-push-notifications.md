>This option available for unity SDK 1.0.6 and up.
 
There is an _Autosubscribe to the notifications_ checkbox in the [[Game of Whales settings|Settings]]. When this checkbox is active, your app will be automatically subscribed to push notifications. 

If you don't want to subscribe automatically, uncheck the _Autosubscribe to the notifications_ option and use _SubscribeToNotifications()_ method in any place in your app to subscribe manually.

**For example:**
```C#
public static void SubscribeToNotifications() {
  Controller.instance.SubscribeToNotifications();
}
```

If a player hasn’t yet approved to receive push notifications from your app, players on iOS will still be seeing an alert with a chance to subscribe. Once the player acts on it, this alert won’t be shown again until this player resets his/her device to the factory settings or the app is deleted from the device for more than one day (per [Apple documentation](https://developer.apple.com/library/content/technotes/tn2265/_index.html#//apple_ref/doc/uid/DTS40010376-CH1-TNTAG42), chapter _Resetting the Push Notifications Permissions Alert on iOS_).


## Notifications events

>It is available since unity sdk 1.0.7

If you use push notifications you should subscribe to _GoW.NotificationsRecieved_ and _GoW.CurrentNotificationRecieved_ events. You will get notifications to process and after the finish of processing you should remove them.

```C#
Gow.CurrentNotificationRecieved(GowNotification notification, 
                 System.Action<GowNotification> removeNotification)
```

| Field | Type | Required | Description |
| ----- |---- | --- | --- |
| notification | GowNotification | yes | Notification for processing |
| removeNotification | System.Action | yes | Action for remove notification |

**For example:**
```C#
Gow.CurrentNotificationRecieved += (GowNotification notification, 
                     System.Action<GowNotification> removeNotification) => {
  //Your event handler for notification
  removeNotification(notification);//Remove notification
};
```

```C#
Gow.NotificationsRecieved(GowNotification[] notifications, 
             System.Action<GowNotification> removeNotification)
```

| Field | Type | Required | Description |
| ----- |---- | --- | --- |
| notifications | GowNotification [] | yes | Array of notifications for processing |
| removeNotification | System.Action | yes | Action for remove notification |

**For example:**
```C#
Gow.NotificationsRecieved += (GowNotification[] notifications, 
                 System.Action<GowNotification> removeNotification) => {
  foreach (GowNotification n in notifications) {
    //Your event handler for notification
    removeNotification(n);//Remove notification 
  }
};
```
 
***

[[NEXT &rarr;|Purchases]]
 