> This article is actual for unity SDK 1.0.12 or less. To get documentation about next versions go [[here|Download&Setup]]. 

### Settings

* In the Unity editor menu: go to **Assets >> Game of Whales >> Settings**.

* Log in by using your **Game of Whales** account.

    [[img/gowSettings_1.png]]
 
* Choose your studio and click **Select**.

    [[img/gowSettings_2.png]]

* Choose your game and click **Select**.

    [[img/gowSettings_3.png]]

* If you have specified your game settings in **Game of Whales**, all necessary data will retrieve automatically.

    [[img/gowSettings_4.png]]
 
    You can also fill out some of the settings manually.

| Field | Description | How to get |
| ----- |---- | --- |
| Firebase Sender Id | _Sender ID_ in [Firebase console](https://console.firebase.google.com/) | Create a Firebase project in the [Firebase console](https://console.firebase.google.com/). <br>Add your app to that project (add different apps for _Android_ and _iOS_). <br> Open your app's settings and go to the _CLOUD MESSAGING_ tab. <br>Copy _Sender ID_ and paste it into the appropriate field.|
| Android Public Key | _License Key_ in [Google Play Developer Console](https://play.google.com) | Add your game to the [Google Play Developer Console](https://play.google.com). <br> Copy YOUR LICENCE KEY FOR THIS APPLICATION and paste it to the appropriate field. |


* In addition, check these options:

 * _Autoconfirm purchase_ - If this option is active, purchase's transaction will be completed automatically. In other cases, close it manually.
 * _Autoconfirm purchase when error_ - If this option is active, purchases' transactions will be completed even if there are errors on the **Game of Whales** side.
 * _Autosubscribe to notifications_ - If this option is active, your app will be automatically subscribed to push notifications. In other cases do it [[manually|Subscribe to push notifications]]. This option is available for 1.0.6 (and up) unity SDK.



Now we are ready to make minor changes in the project code. Read next chapter to learn how to init GOW's SDK.
***

[[NEXT &rarr;|Init]]
