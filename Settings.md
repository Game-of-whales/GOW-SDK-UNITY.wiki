### Settings

* In the Unity editor menu: go to **Assets >> Game of Whales >> Settings**.

* Log in using your account for **The Game of Whales System**.

    ![](http://gameofwhales.com/static/images/documentation/setup_10.png)

* Choose your studio and click **Select**.

    ![](http://gameofwhales.com/static/images/documentation/setup_11.png)

* Choose your game and click **Select**.

    ![](http://gameofwhales.com/static/images/documentation/setup_12.png)

* All necessary data will be retrieved automatically from the **The Game of Whales System**. You can change it, if you need.

    ![](http://gameofwhales.com/static/images/documentation/setup_13.png) 

* Also you should check some options:

 * _Autoconfirm purchase_ - if this option is active, purchases' transactions will be completed automatically. In another case you should close them manually.
 * _Autoconfirm purchase when error_ - if this option is active, purchases' transactions will be completed even if there are errors on **Game of Whales** side.
 * _Autosubscribe to notifications_ - if this option is active, your app will be automatically subscribed to push notifications. In another case you should do this [[manually|Subscribe to push notifications]]. It's available since 1.0.6 unity sdk.

* If you will build your project for _iOS_ you need to do some additional steps:

 * Check that on the _General_ tab of _Xcode_ value _Optional_ is set for _UserNotifications.framework_ item.

    ![](http://gameofwhales.com/static/images/documentation/setup_14.png)

 * Check that on the _Capabilities_ tab of _Xcode_ capability _Push Notifications_ is turned on.

    ![](http://gameofwhales.com/static/images/documentation/setup_15.png)
 
***

[[NEXT &rarr;|Init]]
