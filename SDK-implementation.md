On the previous steps, we added the SDK to a project and made a connection to _gameofwhales.com_. Now we are ready to implement the SDK. Do the following steps for this: 

# Initialization
### Step 1
Init SDK when you init _IStoreListener_.

```java
using GameOfWhales;
//...

void IStoreListener.OnInitialized(IStoreController controller,
        IExtensionProvider extensions)
{
  //..
  //init SDK
  Gow.InitStoreListener(controller, extensions); 
}
```

### Step 2

To send information about purchases to **Game of Whales**, add ```Gow.ProcessPurchase``` call  when you make a purchase.

```java
PurchaseProcessingResult IStoreListener.ProcessPurchase(PurchaseEventArgs e)
  {
      //send information about purchase to GOW
      Gow.ProcessPurchase(e);
      return PurchaseProcessingResult.Complete;
  }
```

If you want to use **Game of Whales** for purchases validation, subscribe to the following events:

```java
void OnEnable()
  {
      //subscribe to purchase events
      Gow.PurchaseCompleted += GowOnPurchaseCompleted;
      Gow.PurchaseChecked += GowOnPurchaseChecked;
  }

  void OnDisable()
  {
      //unsubscribe to purchase events
      Gow.PurchaseCompleted -= GowOnPurchaseCompleted;
      Gow.PurchaseChecked -= GowOnPurchaseChecked;
  }
```


## Special Offers
### Step 3

If you use [special offers](http://www.gameofwhales.com/#/documentation/so), you can use the following code to check special offers existence:    

```java
  var product = _store.products.WithID(productId);
  //try to find replacement for regular product
  var replacement = Gow.GetReplacement(product);
```

You also need to subscribe to the following events:

```java
void OnEnable()
  {
      //subscribe to special offer events
      Gow.ReplacementAppeared += GowOnReplacementAppeared;
      Gow.ReplacementDisappeared += GowOnReplacementDisappeared;
  }

  void OnDisable()
  {
      //unsubscribe to special offer events
      Gow.ReplacementAppeared -= GowOnReplacementAppeared;
      Gow.ReplacementDisappeared -= GowOnReplacementDisappeared;
  }
```

## Notifications
You need to do this chapter steps only if you want to receive [push notifications](http://www.gameofwhales.com/#/documentation/push) from **Game of Whales** in your app.

### Step 4

Register your project in the [Firebase console](http://www.gameofwhales.com/#/documentation/game_fb).

### Step 5
Add [Firebase to your Unity Project](https://firebase.google.com/docs/unity/setup).

### Step 6 (for Android only)
Add a receiver to send  information about notifications to your manifest and specify your [_Android Bundle Identifier_](http://www.gameofwhales.com/#/documentation/game_android) instead APP_BUNDLE.

```java
    <receiver
        android:name="com.gameofwhales.plugin.GOWBroadcastReceiver"
        android:permission="com.google.android.c2dm.permission.SEND">
        <intent-filter>
            <action android:name="com.google.android.c2dm.intent.RECEIVE" />
            <category android:name="APP_BUNDLE"/>
        </intent-filter>
     </receiver>
     
     ...
     </application>
```

### Step 7

Subscribe to the following GoW events:

```java
void OnEnable()
  {
      //subscribe to notification events
      Gow.NotificationRecieved += GowOnNotificationRecieved;
  }

  void OnDisable()
  {
      //unsubscribe to notification events
      Gow.NotificationRecieved -= GowOnNotificationRecieved;
  }
```

### Step 8
Register your token at SDK when you are getting it.

```java
public void OnTokenReceived(object sender,
              Firebase.Messaging.TokenReceivedEventArgs token) {
        Debug.Log("Received Registration Token: " + token.Token);
        //register your token at SDK
        Gow.RegisterToken(token.Token);
        }
```

> If you use **Unity Cloud Build** for iOS project building you need to [enable _Remote Push Notification Capability_](https://forum.unity3d.com/threads/how-do-i-enable-remote-push-notification-capability-using-unity-cloud-build.457812/).


> After the unity package import you can find code examples in the following folder: Plugins >> GameOfWhales >> Examples.
