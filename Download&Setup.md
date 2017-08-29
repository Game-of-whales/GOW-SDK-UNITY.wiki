### Download

Download the latest package version for Unity 5.4 or above from our server: 

[[[img/download.png]]](https://github.com/Game-of-whales/GOW-SDK-UNITY/raw/master/Unity5/gameofwhales-2.0.6.unitypackage)

The previous SDK versions available in our [repository](https://github.com/Game-of-whales/GOW-SDK-UNITY).


### Registration
* Visit our [website](http://gameofwhales.com/#/), create an account and [[register|http://gameofwhales.com/documentation/game]] your game.

[[img/newGame.png]]

* SDK use _In-App Purchasing service_. So it's necessary to [[enable|How to enable the In-App Purchasing service]] the _In-App Purchasing service_ in the Unity Editor.


### Import the SDK Unity package

* In the Unity editor, go to **Assets >> Import Package >> Custom Package** and browse the package location on your hard disk.

* Check all files and press **Import**

 [[img/_importPackage.png]]


* In the Unity editor menu: go to **Window >> Game of Whales**. _GameOfWhalesSettings_ form will be opened.

* Enter [game key](http://www.gameofwhales.com/documentation/game) to _Game ID_ field.  

 [[img/_GowSettings1.png]]

* If you use _Google Cloud Messaging_, fill out _Android Project ID_ field: enter ID which will be used to get a token. You can also specify _Firebase Sender ID_ instead of _Android Project ID_.

* Сheck the option _Debug Logging_ if you need.

* Сheck the option _Enable notifications_ if you want to use push notifications (for iOS only).


[[NEXT &rarr;|SDK implementation]]