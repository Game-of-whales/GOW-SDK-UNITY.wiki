> This article is actual for unity SDK 1.0.12 or less. To get documentation about next versions go [[here|Download&Setup]].  

### Download

Download the version 1.0.12 of package for Unity 5 or above from our server: 

[[[img/download.png]]](https://github.com/Game-of-whales/GOW-SDK-UNITY/raw/master/Unity%205/gow_sdk_1_0_12.unitypackage)

The previous SDK versions available in our [repository](https://github.com/Game-of-whales/GOW-SDK-UNITY).

### Registration
* Visit our [website](http://gameofwhales.com/#/), create an account, [[register|http://gameofwhales.com/#/documentation/game]] your game and set its parameters.

[[img/newGame.png]]

| Field | Description | How to get |
| ----- |---- | --- |
| Game Key | Your game's security key | It's generated automatically when you add your game to **Game of Whales**.|
| Special Offer Payload Key | Used for the [[verification|Special offer verification]] of purchases that made through special offers which were registered in **Game of Whales**.| It's generated automatically when you add your game to **Game of Whales**. |
| Firebase Sender ID | _Sender ID_ in [Firebase console](https://console.firebase.google.com/) | Create a Firebase project in the [Firebase console](https://console.firebase.google.com/). <br>Add your app to that project (add different apps for _Android_ and _iOS_). <br>Open your app's settings and go to the _CLOUD MESSAGING_ tab. <br>Copy _Sender ID_ and paste it into the appropriate field on the [Game Settings](http://gameofwhales.com/#/documentation/game) page.|
| Firebase Server Key | _Server Key_ in [Firebase console](https://console.firebase.google.com/) | Create a Firebase project in the [Firebase console](https://console.firebase.google.com/). <br>Add your app to that project (add different apps for _Android_ and _iOS_). <br> Open your app's settings and go to the _CLOUD MESSAGING_ tab. <br>Copy _Server Key_ and paste it into the appropriate field on the [Game Settings](http://gameofwhales.com/#/documentation/game) page.|
| Android Public License Key | _License Key_ in [Google Play Developer Console](https://play.google.com) | Add your game to the [Google Play Developer Console](https://play.google.com). <br> Copy YOUR LICENCE KEY FOR THIS APPLICATION and paste it into the appropriate field on the [Game Settings](http://gameofwhales.com/#/documentation/game) page. |
| Android Bundle Identifier | Bundle identifier for your game| Add your game into the [Google Play Developer Console](https://play.google.com). <br> Copy the information under the game title in the console and paste it into the appropriate field on the [Game Settings](http://gameofwhales.com/#/documentation/game) page. |
| Android Notification Icon | Icon's title, which will be added to push notifications from **Game of Whales**. |In _Unity Editor_ add (or replace the existing file) your game icon to the following folder: **Plugins** >> **Android** >> **res** >> _drawable_. Enter a name for the icon in the appropriate field on the [Game Settings](http://gameofwhales.com/#/documentation/game) page. |
| iOS Bundle Identifier | Bundle Identifier in **iOS Developer Center**|Sign in to the **iOS Developer Center**. Click on the _Certificates, Identifiers, and Profiles_. Choose _Identifiers_ from _iOS Apps_ list. Click on the _App IDs_ tab, select your game and copy _iOS Bundle Identifier_. Paste it into the appropriate field on [Game Settings](http://gameofwhales.com/#/documentation/game) page. |


* [[Enable|How to enable the In-App Purchasing service]] the In-App Purchasing service in the Unity Editor, to let the SDK use _In-App Purchasing service_.

* Register your project in the [_Firebase console_](https://console.firebase.google.com) (the SDK uses [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/) to send push notifications to the users). It's necessary for correct work of push notifications.

### Import the SDK Unity package

* In the Unity editor, go to **Assets >> Import Package >> Custom Package** and browse the package location on your hard disk.

* Check all files and press **Import**

[[img/importPackage.png]]

* Check Game of whales SDK menu items **Assets >> Game of Whales >> Settings**

[[img/menuItems.png]]

> If you build your game for _iOS_, you need to get _GoogleService-Info.plist_ file from the [_Firebase console_](https://console.firebase.google.com) and add it into the folder: **Editor** >> **GameOfWhales** and replace the existing file.  

[[NEXT &rarr;|_Settings]]
