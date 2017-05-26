> This article is actual for unity SDK 1.0.12 or less. To get documentation about next versions go [[here|Download&Setup]]. 

>_Autosubscribe to the notifications_ option available for unity SDK 1.0.6 and up.
 
There is an _Autosubscribe to the notifications_ checkbox in the [[Game of Whales settings|Settings]]. When this checkbox is active, your app will be automatically subscribed to push notifications. 

If you don't want to subscribe automatically, uncheck the _Autosubscribe to the notifications_ option and use _SubscribeToNotifications()_ method in any place in your app to subscribe manually.

**For example:**
```C#
public static void SubscribeToNotifications() {
  Controller.instance.SubscribeToNotifications();
}
```

If a player didn't approve receiving push notifications from your app, on iOS he/she still get an alert with the option to subscribe. Once the player reacts to the alert, it won’t be shown again until the player resets the device to the factory settings, or delete the app for more than one day (per [Apple documentation](https://developer.apple.com/library/content/technotes/tn2265/_index.html#//apple_ref/doc/uid/DTS40010376-CH1-TNTAG42), chapter _Resetting the Push Notifications Permissions Alert on iOS_)


## Notifications events

>It is available since unity SDK 1.0.7

If you use push notifications, subscribe the _GoW.NotificationsRecieved_ and _GoW.CurrentNotificationRecieved_ events. You will get notifications of the process and after the processing has finished remove them.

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
 