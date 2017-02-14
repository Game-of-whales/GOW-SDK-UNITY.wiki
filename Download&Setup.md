### Download

Download latest package version for Unity 5 from our server: 

[[[https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/Docs/Images/download.png]]](https://github.com/Game-of-whales/GOW-SDK-UNITY)

Previous Game of whales SDK versions available in our [repository] (https://github.com/Game-of-whales/GOW-SDK-UNITY).

### Registration
* Head over [here](http://gameofwhales.com/#/), have a short registration, [[register|http://gameofwhales.com/#/documentation/game]] your game and set it's parameters.

    ![](http://gameofwhales.com/static/images/documentation/setup_3.png)

| Field | Description | How to get |
| ----- |---- | --- |
| Game Key | Your game's security key | It's generated automatically when you add you game to **Game of Whales**.|
| Special Offer Payload Key | It is used for the [[verification|Special offer verification]] of purchases that are done through special offers which are registered in **Game of Whales** | It's generated automatically when you add you game to **Game of Whales**. |
| Firebase Sender ID | _Sender ID_ in [Firebase console](https://console.firebase.google.com/) | Create a Firebase project in the [Firebase console](https://console.firebase.google.com/), if you don't already have one. <br>Add your app in this project, if you don't already do it. You should add different apps for _Android_ and for _iOS_. <br> Open your app's settings and go to _CLOUD MESSAGING_ tab. <br>Copy _Sender ID_ and paste it to the appropriate field on [Game Settings] (http://gameofwhales.com/#/documentation/game) page.|
| Firebase Server Key | _Server Key_ in [Firebase console](https://console.firebase.google.com/) | Create a Firebase project in the [Firebase console](https://console.firebase.google.com/), if you don't already have one. <br>Add your app in this project, if you don't already do it. You should add different apps for _Android_ and for _iOS_. <br> Open your app's settings and go to _CLOUD MESSAGING_ tab. <br>Copy _Server Key_ and paste it to the appropriate field on  [Game Settings] (http://gameofwhales.com/#/documentation/game) page.|
| Android Public License Key | _License Key_ in [Google Play Developer Console](https://play.google.com) | Add your game in [Google Play Developer Console](https://play.google.com). <br> Copy YOUR LICENCE KEY FOR THIS APPLICATION and paste it to appropriate field on  [Game Settings] (http://gameofwhales.com/#/documentation/game) page. |
| Android Bundle Identifier | Bundle identifier for your game| Add your game in [Google Play Developer Console](https://play.google.com). <br> Copy information under the game title in the console and paste it to appropriate field on  [Game Settings] (http://gameofwhales.com/#/documentation/game) page. |
| Android Notification Icon | Icon's title, which will be added to push notifications from **Game of Whales**. |In _Unity Editor_ add (or replace existing file) your game icon to the following folder: **Plugins** >> **Android** >> **res** >> _drawable_. Enter the name of this icon to appropriate field on  [Game Settings] (http://gameofwhales.com/#/documentation/game) page. |
| iOS Bundle Identifier | Bundle Identifier in **iOS Developer Center**|Sign in to the **iOS Developer Center**. Click on the _Certificates, Identifiers and Profiles_. Choose _Identifiers_ from _iOS Apps_ list. Click on the _App IDs_ tab, select your game and copy _iOS Bundle Identifier_. Paste it to appropriate field on  [Game Settings] (http://gameofwhales.com/#/documentation/game) page. |


* SDK uses In-App Purchasing service, so, you should [[enable|How to enable the In-App Purchasing service]] the _In-App Purchasing service_ in Unity Editor.

* SDK uses [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/) to sending push notifications to users. So, you should register your project in the [_Firebase console_](https://console.firebase.google.com). It's necessary for correct work of push notifications.

### Import the SDK Unity package

* In the Unity editor go to **Assets >> Import Package >> Custom Package** and browse to the package location on your hard disk.

* Check all files and press **Import**

    ![](http://gameofwhales.com/static/images/documentation/setup_1.png)

> If you build your game for _iOS_, you need to get _GoogleService-Info.plist_ file from the [_Firebase console_](https://console.firebase.google.com) and add it to the folder: **Editor** >> **GameOfWhales**. You should replace existing file. If you build the game for _Android_, it isn't necessary to do.  

[[NEXT &rarr;|Settings]]
