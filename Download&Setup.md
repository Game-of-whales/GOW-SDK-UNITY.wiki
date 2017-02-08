### Download

* _Game of Whales Unity SDK_ is available as an Unity Package. [Download](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/Unity%205/gow_sdk_1_0_6.unitypackage) the Unity SDK Package from this [repository] (https://github.com/Game-of-whales/GOW-SDK-UNITY)

    > _Game of Whales Unity SDK_ is available only for **Unity 5**.

### Preparing to import

* Head over [here](http://gameofwhales.com/#/), have a short registration, [[register|http://gameofwhales.com/#/documentation/game]] your game and set it's parameters.

    ![](http://gameofwhales.com/static/images/documentation/setup_3.png)

| Field | Description | How to get |
| ----- |---- | --- |
| Game Key | Your game's security key | It's genereted automatically when you add you game to **Game of Whales**.|
| Special Offer Payload Key | It is used for the verification of purchases that are done through special offers which are registered in Game of Whales | It's genereted automatically when you add you game to **Game of Whales**. |
| Firebase Sender ID | Sender ID in [Firebase console](https://console.firebase.google.com/) | Create a Firebase project in the [Firebase console](https://console.firebase.google.com/), if you don't already have one. <br>Add your app in this project, if you don't already do it. You should add different apps for _Android_ and for _iOS_. <br> Open your app's settings and go to _CLOUD MESSAGING_ tab. <br>Copy _Sender ID_ and paste it to the appropriate field on [Game Settings] (http://gameofwhales.com/#/documentation/game) page.|
| Firebase Server Key | Server Key in [Firebase console](https://console.firebase.google.com/) | Create a Firebase project in the [Firebase console](https://console.firebase.google.com/), if you don't already have one. <br>Add your app in this project, if you don't already do it. You should add different apps for _Android_ and for _iOS_. <br> Open your app's settings and go to _CLOUD MESSAGING_ tab. <br>Copy _Server Key_ and paste it to the appropriate field on  [Game Settings] (http://gameofwhales.com/#/documentation/game) page.|

* In the Unity editor you should [[enable|How to enable the In-App Purchasing service]] the _In-App Purchasing service_.

* You should register your project in the [_Firebase console_](https://console.firebase.google.com). It's necessary for correct work of push notifications.

### Import the SDK Unity package

* In the Unity editor go to **Assets >> Import Package >> Custom Package** and browse to the package location on your hard disk.

* Check all files and press **Import**

    ![](http://gameofwhales.com/static/images/documentation/setup_1.png)

* If you build your game for _iOS_, you need to get _GoogleService-Info.plist_ file from the [_Firebase console_](https://console.firebase.google.com) and add it to the folder: **Editor** >> **GameOfWhales**. You should replace existing file. If you build the game for _Android_, it isn't necessary to do.  

[[NEXT &rarr;|Settings]]
