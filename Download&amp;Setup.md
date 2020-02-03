### Download

Download the latest package version for Unity 5.4 or above from our server: 

[[[img/download.png]]](https://github.com/Game-of-whales/GOW-SDK-UNITY/releases/download/2.0.36/gameofwhales-package-2.0.36.unitypackage)


### Registration
* Visit our [website](http://gameofwhales.com/#/), create an account and [[register|http://gameofwhales.com/documentation/game]] your game.

[[https://www.gameofwhales.com/sites/default/files/documentation/sdk_game_settings.png]]



### Import the SDK Unity package

* In the Unity editor, go to **Assets >> Import Package >> Custom Package** and browse the package location on your hard disk.

* Check all files and press **Import**

 [[https://www.gameofwhales.com/sites/default/files/documentation/sdk_import_package.png]]


* In the Unity editor menu: go to **Window >> Game of Whales**. _GameOfWhalesSettings_ form will be opened.

* Enter [game key](http://www.gameofwhales.com/documentation/game) to _Game ID_ field.  

 [[https://www.gameofwhales.com/sites/default/files/documentation/sdk_settings.png]]

* If you use _Google Cloud Messaging_, fill out _Android Project ID_ field: enter ID which will be used to get a token. You can also specify _Firebase Sender ID_ instead of _Android Project ID_.

* Сheck  _Debug Logging_ option if you need it.

* Сheck  _Enable notifications_ option if you want to use push notifications (for iOS only).

* Check _Notification Service_ option if you want [to send push notifications with images](https://github.com/Game-of-whales/GOW-SDK-UNITY/wiki/SDK-implementation#step-12-rich-notifications-on-ios-devices-optional) (for iOS only).

* Fill _Bundle postfix_ field if you want [to send push notifications with images](https://github.com/Game-of-whales/GOW-SDK-UNITY/wiki/SDK-implementation#step-12-rich-notifications-on-ios-devices-optional) (for iOS only).

> _Notification Service_ option and _Bundle postfix_ field are actual only for Unity 2017 and more.

> **NOTE about Android X**: if your project uses the libraries for _Android X_, [**download com.gameofwhales.sdkx-&lt;version&gt;.aar**](https://github.com/Game-of-whales/GOW-SDK-UNITY/releases/download/2.0.36/com.gameofwhales.sdkx-2.0.36.aar) library, remove **com.gameofwhales.sdk-&lt;version&gt;.aar** from your project and add **com.gameofwhales.sdkx-&lt;version&gt;.aar**. _&lt;version&gt;_ is the number of used SDK version. It's supported since 2.0.32 version of SDK.


[[NEXT &rarr;|SDK implementation]]