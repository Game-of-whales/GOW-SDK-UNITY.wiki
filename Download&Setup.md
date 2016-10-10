### Download

* _Game of Whales Unity SDK_ is avaliable as an Unity Package. [Download](https://github.com/Game-of-whales/GOW-SDK-UNITY/raw/master/Unity%205/gow_sdk_1_0_1.unitypackage) the Unity SDK Package from this [repository] (https://github.com/Game-of-whales/GOW-SDK-UNITY)

    > _Game of Whales Unity SDK_ is avaliable only for **Unity 5**.


### Preparing to import

* Head over [here](http://gameofwhales.com/#/), have a short registration, [[register|http://liara.gameofwhales.com/#/documentation/game]] your game and get your game key.

* In the Unity editor you should enable the In-App Purchasing service.

* You should register your project in the Firebase console. It's necessary for correctly work of push notifications.

### Import the SDK Unity package

* In the Unity editor go to **Assets >> Import Package >> Custom Package** and browse to the package location on your hard disk.

* Check all files and press **Import**

    ![](http://gameofwhales.com/static/images/documentation/setup_1.png)

### Settings

* In the Unity editor menu: go to **Assets >> Game of Whales >> Settings**.

* Fill information about your game key, android game id and android game key.

    ![](http://gameofwhales.com/static/images/documentation/setup_4.png) 

> You can find your 
* _Game key_ on the [[game settings|http://liara.gameofwhales.com/#/documentation/game]] page
* _Android Game Id_ in the _Firebase Console_
* _Android Public Key_ in the _Google Play Developer Console_

### Init system

In order to start working with the **Game of Whales System** you should initialize it. For this call the following method of class _GameOfWhales.Gow_:

    public static void Init(string[] productIds = null)

| Field | Type | Required | Description |
| ----- |---- | --- | --- |
| productIds | array of strings | no | Array of purchased products ID |

Run your game. The information about it began to collect and display on the [[dashboard|http://liara.gameofwhales.com/#/documentation/dashboard]]. In a few days you will get data for analyzing.

### Tracking purchases 

You can submit information about your game purchases to the **Game of Whales System**. For this call the following method when you make a purchase:

    public static void Buy(string productId)
    public static void Buy(Product product)
    public static void Buy(SpecialOffers.Replacement replacement)

| Field | Type | Required | Description |
| ----- |---- | --- | --- |
| productId | string | yes | Purchased product ID |
| product | Product | yes | Purchased product |
| replacement | SpecialOffers.Replacement | yes | Product's replacement. To get available replacements you should use _GetReplacements_ method |

    public static SpecialOffers.Replacement GetReplacement(Product product)
    public static SpecialOffers.Replacement GetReplacement(string productId)
| Field | Type | Required | Description |
| ----- |---- | --- | --- |
| productId | string | yes | Purchased product ID |
| product | Product | yes | Purchased product |
| replacement | Replacement | returned | A special offer with lowest price |

Run your game. The information about it began to collect and display on the [[dashboard|http://liara.gameofwhales.com/#/documentation/dashboard]]. In a few days you will get data for analyzing.

***

[[NEXT &rarr;|STUDIO]]
