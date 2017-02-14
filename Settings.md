### Settings

* In the Unity editor menu: go to **Assets >> Game of Whales >> Settings**.

* Log in using your account for **Game of Whales**.

    ![](http://gameofwhales.com/static/images/documentation/setup_10.png)

* Choose your studio and click **Select**.

    ![](http://gameofwhales.com/static/images/documentation/setup_11.png)

* Choose your game and click **Select**.

    ![](http://gameofwhales.com/static/images/documentation/setup_12.png)

* If you has specified your game settings in **Game of Whales**, all necessary data will be retrieved automatically.

    ![](http://gameofwhales.com/static/images/documentation/setup_13.png) 

    You also can fill out some settings manually.

| Field | Description | How to get |
| ----- |---- | --- |
| Firebase Sender Id | _Sender ID_ in [Firebase console](https://console.firebase.google.com/) | Create a Firebase project in the [Firebase console](https://console.firebase.google.com/), if you don't already have one. <br>Add your app in this project, if you don't already do it. You should add different apps for _Android_ and for _iOS_. <br> Open your app's settings and go to _CLOUD MESSAGING_ tab. <br>Copy _Sender ID_ and paste it to the appropriate field.|
| Android Public Key | _License Key_ in [Google Play Developer Console](https://play.google.com) | Add your game in [Google Play Developer Console](https://play.google.com). <br> Copy YOUR LICENCE KEY FOR THIS APPLICATION and paste it to appropriate field. |


* Also you should check some options:

 * _Autoconfirm purchase_ - if this option is active, purchases' transactions will be completed automatically. In another case you should close them manually.
 * _Autoconfirm purchase when error_ - if this option is active, purchases' transactions will be completed even if there are errors on **Game of Whales** side.
 * _Autosubscribe to notifications_ - if this option is active, your app will be automatically subscribed to push notifications. In another case you should do this [[manually|Subscribe to push notifications]]. It's available since 1.0.6 unity sdk.



So, now we are ready to make small changes in project code. How to init GOW SDK read next chapter. 
***

[[NEXT &rarr;|Init]]
