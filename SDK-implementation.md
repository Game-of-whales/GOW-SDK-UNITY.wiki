> The SDK is not supported if the app launches in Unity Editor.

On the previous steps, we added the SDK to a project and made a connection to _gameofwhales.com_. Now we are ready to implement the SDK. Do the following steps for this.

Pay attention that the SDK will ask the following permissions on the Android user's device:
```java
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
``` 

> **NOTE about Android X**: if your project uses the libraries for _Android X_, [**download com.gameofwhales.sdkx-&lt;version&gt;.aar**](https://github.com/Game-of-whales/GOW-SDK-UNITY/releases/download/v2.0.32/com.gameofwhales.sdkx-2.0.32.aar) library, remove **com.gameofwhales.sdk-&lt;version&gt;.aar** from your project and add **com.gameofwhales.sdkx-&lt;version&gt;.aar**. _&lt;version&gt;_ is the number of used SDK version. It's supported since 2.0.32 version of SDK.


# Initialization
### Step 1

Init the _GOW SDK_ when you start your app.

If you use _Unity In-App Purchasing service_ you can do the initialization like this:  

```cs
    GameOfWhales.OnInitialized += OnGameOfWhalesInitialized;(Optional)
    GameOfWhales.OnConnected += OnGameOfWhalesConnected;(Optional)
    
    GameOfWhales.Init(GameOfWhales.GetCurrentStore());
```

> The subscription to `OnGameOfWhalesInitialized` is needed just if you want to get information that the SDK has been initialized.

> `OnConnected` is called after the GOW server response with `dataReceived`: `true`. If there was no response from the GOW server, there was an error during the request to the server or the game is offline, `dataReceived` is `false`. `OnConnected` callback is supported since 2.0.32 version of SDK.


In other cases, you should specify the default store manually. For example:

```cs
   #if UNITY_IOS
        string store = GameOfWhales.STORE_APPLEAPPSTORE;
   #else
        // any value from the list: STORE_GOOGLEPLAY, STORE_SAMSUNG     
        string store = GameOfWhales.STORE_GOOGLEPLAY;
   #endif
        
        GameOfWhales.Init(store);
```

> **GDPR NOTE**: By default, the SDK uses advertisement ID (IDFA) as a user ID to send events to **Game of Whales** server. In order to work in a non-personal mode when a random value will be used as a user ID, the SDK should be initialized as follows:

 ```cs
	bool nonPersonal = true;
	GameOfWhales.Init(GameOfWhales.STORE_GOOGLEPLAY, nonPersonal);
```
> The random value will be defined for the first event and it will be kept for all events until the game is removed/re-installed from the device.

# Purchases
### Step 2

#### Purchases with verification on GOW server side


>Check that _Android Bundle Identifier_ and _Android Public License Key_ (for Android app) and _iOS Bundle Identifier_ (for iOS app) have been filled on [_Game Settings_](http://www.gameofwhales.com/documentation/game#game-settings) page before you will make a purchase.

>Pay attention! *Game of Whales* doesn't support purchases from *Unity editor* directly.

To send information about purchases to **Game of Whales**, add ```InAppPurchased``` call when you make a purchase.

```cs
PurchaseProcessingResult IStoreListener.ProcessPurchase(PurchaseEventArgs e)
  {
      GameOfWhales.InAppPurchased(
            e.purchasedProduct.definition.id,
            (float)e.purchasedProduct.metadata.localizedPrice,
            e.purchasedProduct.metadata.isoCurrencyCode,
            e.purchasedProduct.transactionID,
            e.purchasedProduct.receipt);
  }
```

If you don't use _Unity IAP Service_ you need creating receipt value in [the special format](http://www.gameofwhales.com/documentation/receipts-formats).

If you want to use **Game of Whales** for purchases validation, subscribe to the following events:

```cs
  void Start()
  {
      GameOfWhales.OnPurchaseVerified += OnPurchaseVerified;
  }
```

The verify state can be:

* _VERIFY_STATE_LEGAL_ - a purchase is normal.
* _VERIFY_STATE_ILLEGAL_ - a purchase is a cheater's.
* _VERIFY_STATE_UNDEFINED_ - GOW server couldn't define the state of purchase. 




#### Purchases without verification on GOW server side

> The method is available since v.2.0.24 SDK version

In order to send information about purchases without verification on **Game of Whales** side, call `Purchase` method. For example:

```cs
	string productID = "product_10";
	string currency = "USD";
	double price = 1.99;
	    
	GameOfWhales.Purchase(productID, currency, price * 100);
```

> Pay attention that all purchases received through `Purchase` method (including refunds, restores, cheater's purchases) will increase the stats. So in order to have correct stats, a game developer should verify purchases on the game side and send the data only about legal purchases to **Game of Whales** system.

# Special Offers

You need to do this chapter steps only if you want to use [special offers](http://www.gameofwhales.com/documentation/special-offers) from **Game of Whales** in your app.

### Step 3  

Before any product can be used in a special offer it has to be bought by someone after SDK has been implemented into the game. Please make sure your game has at least one purchase of the product that is going to be used in the special offer.
If you want to create a special offer for an in-game resource, please, make sure your game has at least one _converting_ event with the appropriate resource.

In order to receive the information regarding special offers' availability, subscribe to the following events **when the application is initialized**: 

```cs
        GameOfWhales.OnSpecialOfferAppeared += OnOfferAppeared;
        GameOfWhales.OnSpecialOfferedDisappeared += OnOfferDisappeared;
```

In order to get the data about [anti-churn offers](https://www.gameofwhales.com/documentation/anti-churn-offers), subscribe to the following event **when the application is initialized**: 

```cs
        GameOfWhales.Instance.OnFutureSpecialOfferAppeared += OnFutureSpecialOfferAppeared;
```

> Pay attention that the subscriptions are not supported if you launch the app from Unity editor.

You should decide what you want to do with the offer if the appropriate event has happened. For example, once _OnOfferDisappeared_ event is received, you should remove all the graphical indications for the special offer from the game.


In order to receive special offer call the following method:
```cs
    SpecialOffer offer = GameOfWhales.GetSpecialOffer(id);
    if (offer != null)
    { ....
```


Special offer can influence a product's price(except in-app purchases):
```cs
if (offer.HasPriceFactor())
  {
    price *= offer.priceFactor;
  }
```

Special offer can also influence count (count of coins, for example) which a player receives by purchase:
```cs
  if (offer.HasCountFactor())
  {
    coins *= offer.countFactor;
  }
```

It's possible to pass [custom data](https://www.gameofwhales.com/documentation/custom-data) to special offers. In order to get the data in the game's side, use _customValues_ parameter of  _SpecialOffer_ class.
```cs
   string str = offer.customValues["your_string"].ToString();
   int number = int.Parse (offer.customValues["your_int"].ToString());
   bool boolean = bool.Parse (offer.customValues["your_bool"].ToString());
```


# Notifications
You need to do this chapter steps only if you want to receive [push notifications](http://www.gameofwhales.com/documentation/push-notifications) from **Game of Whales** in your app.

### Step 4 (only if you use Firebase or Google Cloud Messaging)
Register your project in the [Firebase console](http://www.gameofwhales.com/documentation/firebase-settings).

### Step 5 (only if you use Firebase)
Add [Firebase to your Unity Project](https://firebase.google.com/docs/unity/setup) and register your firebase token in the SDK when you are getting it.

```cs
public void OnTokenReceived(object sender,
              Firebase.Messaging.TokenReceivedEventArgs token) {
        Debug.Log("Received Registration Token: " + token.Token);
        //register your token at SDK
         GameOfWhales.UpdateToken(token, GameOfWhales.PROVIDER_FCM);
        }
```

### Step 6 (only if you use Google Cloud Messaging)

Open _GameOfWhalesSettings_ form (in the Unity editor menu: go to **Window >> Game of Whales**) and enter _Android Project ID_ which will be used to get a token. You can also specify _Firebase Sender ID_ instead of _Android Project ID_.


> If you don't use "Google Cloud Messaging" leave the "Android Project ID" field on the Unity settings as blank.


Check that the following libraries were added to your android project:

```
play-services-base-xxx.aar
play-services-basement-xxx.aar
play-services-gcm-xxx.aar
play-services-identity-xxx.aar
play-services-iid-xxx.aar
play-services-tasks-xxx.aar
support-v4-yyy.aar
```

### Step 7 (for iOS only)

Enable the _Push Notifications_ option in the _Xcode_.

<img src=http://www.gameofwhales.com/sites/default/files/documentation/iOS%20notification.png>

> If you are building your iOS project with unity cloud build, you need to [enable _Remote Push Notification Capability_](https://forum.unity3d.com/threads/how-do-i-enable-remote-push-notification-capability-using-unity-cloud-build.457812/).

### Step 8 (for iOS only)
Call ```RegisterForNotifications()``` method in any place of your app where the user should approve receiving notifications.

```cs
    GameOfWhales.RegisterForNotifications();
```

### Step 9 (for Android only)
Add a receiver to send the information about notifications to your manifest and specify your [_Android Bundle Identifier_](http://www.gameofwhales.com/documentation/android-settings) instead of _APP_BUNDLE_.

```cs
     <receiver
        android:name="com.gameofwhales.sdk.util.GOWBroadcastReceiver"
        android:permission="com.google.android.c2dm.permission.SEND">
            <intent-filter>
               <action android:name="com.google.android.c2dm.intent.RECEIVE" />
               <category android:name="APP_BUNDLE"/>
            </intent-filter>
        </receiver>
     
     ...
     </application>
```

Add the next permissions to your manifest and specify your [_Android Bundle Identifier_](http://www.gameofwhales.com/documentation/android-settings) instead _APP_BUNDLE_.

```cs
<uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
<permission android:name="APP_BUNDLE.permission.C2D_MESSAGE" android:protectionLevel="signature" />
<uses-permission android:name="APP_BUNDLE.permission.C2D_MESSAGE" />
```

>If you haven't had an android manifest in your project yet, you can use GOWAndroidManifest.xml from SDK, but you need renaming of it to AndroidManifest.xml and replace _APP_BUNDLE_ to your [_Android Bundle Identifier_](http://www.gameofwhales.com/documentation/android-settings) wherever it is defined. 


### Step 10
In order to send the information to **Game of Whales** regarding a player's reaction on a push notification (to increase push campaign's _Reacted_ field) of an already started app call the following method:

```
GameOfWhales.OnPushDelivered += OnPushDelivered;
...
private void OnPushDelivered(SpecialOffer offer, string campID, string title, string message)
    {
    	//Show the notification to a player and then call the following method
        GameOfWhales.PushReacted(campID);
    }
```

### Step 11
In order to enable or disable push notifications, use the following method:

```cs
	GameOfWhales.SetPushNotificationsEnable(false);
```

### Step 12 Rich notifications on iOS devices (optional)

> Pay attention that this step is actual only for _Unity 2017_.

If you want to send push notifications with images on iOS devices, you need to do the following steps:

* Open _GameOfWhalesSettings_ form in _Unity_ project (go to **Window** >> **Game of Whales**) and check **Notification Service** option.
* Create a certificate for ``{your_app_id}.notificationservice`` bundle. 
* Specify extension's bundle id in  _Bundle postfix_ field of _GameOfWhalesSettings_ form in _Unity_ project.
* Generate _XCODE_ project by using _Unity_. _Notification Service Extension_ will be automatically added to the project.

> Make sure that _deployment target_ is 10 because in some cases _Notification Service Extension_ does not work on devices with the iOS version less than _deployment target_ version.

[[https://www.gameofwhales.com/sites/default/files/documentation/sdk_dep_target.png]]


In order to check notifications implementation send [a test notification](http://www.gameofwhales.com/documentation/how-send-test-push-notification).


# Profiles
### Step 13
You can send additional data about your players by using the ```Profile``` method. ```Profile``` method should be called if key parameters of your app or a player have changed.

>If you send more than 3000 properties, *Game of Whales* will sort all properties alphabetically and will save only the first 3000.

>If the length of a string-type property is more than 64 characters, *Game of Whales* will save only the first 64 characters.

For example:
```cs
GameOfWhales.Profile(new Dictionary<string, object> {
	            {"coins", coins},
	            {"class", userClass},
	            {"gender", gender},
	            {"location", location},
	            {"level", level}
	        });
```

# Converting
### Step 14

If you are going to use [AI offers](https://www.gameofwhales.com/documentation/ai-offers) functionality you need to send to **Game of Whales** information about players' game activity by using _Converting_ method. _Converting_ method should be called to show what exactly the player spent and what he got instead of spent resources. [Read more...](https://www.gameofwhales.com/documentation/ai-offers#aiData)

For example:

Someone bought one _bike_1_ for _1000 coins_ and _50 gas_. You should call the following method to reflect this operation in **Game of Whales**: 

```cs
GameOfWhales.Converting(new Dictionary<string, int> {
            {"coins", -1000},
            {"gas", -50},
            {"bike_1", 1}
        }, "shop");
```

Another sample: someone bought the main pack for $5. It was an in-app purchase with _mainPack_ SKU. The pack included _100 coins_ and _1 bike_. In order to send the data that the player got _100 coins_ and _1 bike_ after the purchase of _mainPack_ to **Game of Whales**, the following ```Converting``` method should be called:

```cs
GameOfWhales.Converting(new Dictionary<string, int> {
            {"mainPack", -1},
            {"coin", 100},
            {"bike", 1}
        }, "shop");
```

There are 2 additional methods that can be used instead of ```Converting``` method:


* ```Consume``` - to show that a player spends a certain amount of one resource for the purchase of a quantity of another resource.

For example:
```cs
    GameOfWhales.Consume("coins", 1000, "gas", 50, "shop");
```
It means that someone spent 1000 "coins" for 50 "gas" in "shop".


* ```Acquire``` - to show that a player acquires a certain amount of one resource and spends a quantity of another resource. The method can be used for _in-app_ and _in game_ items.  It's important to call ```acquire``` method for _in-app_ items after ```InAppPurchased```. For example: 

```cs
   GameOfWhales.Acquire("coins", 10000, sku, 1, "bank");
```

It means that someone has acquired 10000 "coins" for 1 "sku" in "bank".

```Consume``` and ```Acquire``` methods can be called when one resource is changed to another resource. In more complicated cases (for example, when one resource is spent for several types of resources) ```Converting``` method should be called.


# Cross promotion ads
> It's supported since version 2.0.20 of SDK for Unity.

To handle the ads set in **Game of Whales**, you need to do some actions: 

### Step 15

Subscribe to the following events to get the information about the current state of the ads:

```cs
	GameOfWhales.OnAdClosed += OnAdClosed;
        GameOfWhales.OnAdLoadFailed += OnAdLoadFailed;
        GameOfWhales.OnAdLoaded += OnAdLoaded;
```

### Step 16

Start to load the ads at any place of your code (for example, during the launch of the game):

```cs
	GameOfWhales.LoadAd();
```

### Step 17

Add the following code to the part of your game where you want to show the ads:  

```cs
	if (GameOfWhales.IsAdLoaded())
        {
            GameOfWhales.ShowAd();
        }
	else
	{
            GameOfWhales.LoadAd();
	}
```

# Profile's properties

### Step 18

You can get some profile's properties defined on **Game of Whales** side via SDK.

For example, you can get the profile's property `group` by using the following code:

```cs
	var properties = GameOfWhales.GetProperties();
	if (properties.ContainsKey("group"))
	{
	    var group = properties["group"] as string;
	}
```

You can also receive the profile's group by using the special method:
```cs
	var group = GameOfWhales.GetUserGroup();
```


# A/B testing (experiments)

> It's supported since version 2.0.29 of SDK for Unity.

### Step 19

In order to start working with experiments, it's needed to be subscribed to the following events:
 
```cs
     GameOfWhales.SetStartExperimentDelegate(CanStartExperiment);
     GameOfWhales.OnExperimentEnded += OnExperimentEnded;
```


In order to confirm that the player should take part in the experiment, it's needed to return `true` in `experiment delegate`:

```cs
   public bool CanStartExperiment(Experiment experiment)
   {
   	//Read experiment.payload, apply changes for experiment and return `true` if changes were applied
	return true;
   }
```

In order to check if there is an experiment at the start of the application, subscribe to `OnConnected` callback (see _Step 1_). If the experiment exists, `CanStartExperiment` delegate will be called before `OnConnected`.


When the experiment is finished, `OnExperimentEnded` method will be called. You are able to remove all experiment changes or keep them for further work regardless of the experiment:

```cs
  private void OnExperimentEnded(Experiment experiment)
  {
       //Remove experiment changes or keep them
  }
```


> You can find code examples [here](https://github.com/Game-of-whales/GOW-SDK-UNITY/tree/master/Unity5/Examples).

Pay attention that the SDK sends immediately only "login" and "purchase" events. Other events ("token", "profile", etc) are collected in the bulk and sent time by time.