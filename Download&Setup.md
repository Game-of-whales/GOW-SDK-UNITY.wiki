### Download

* _Game of Whales Unity SDK_ is avaliable as an Unity Package. [Download](https://github.com/Game-of-whales/GOW-SDK-UNITY/raw/master/Unity%205/gow_sdk_1_0_1.unitypackage) the Unity SDK Package from this [repository] (https://github.com/Game-of-whales/GOW-SDK-UNITY)

    > _Game of Whales Unity SDK_ is avaliable only for **Unity 5**.


### Preparing to import

* Head over [here](http://gameofwhales.com/#/), have a short registration, [[register|http://liara.gameofwhales.com/#/documentation/game]] your game and get your game key.


* In the Unity editor enable the _In-App Purchasing_ service. If you have this services enabled, just skip to next step. 

    >To enable the service go to **Window >> Services**, click _In-App Purchasing_, answer the question about age requirements, press **Enable** on the next step, after that press **Import**. After that you can see _UnityPurchasing_ folder in _Project_ window. 

    > ![](http://gameofwhales.com/static/images/documentation/setup_5.png)
![](http://gameofwhales.com/static/images/documentation/setup_9.png)
![](http://gameofwhales.com/static/images/documentation/setup_6.png)
![](http://gameofwhales.com/static/images/documentation/setup_7.png)
![](http://gameofwhales.com/static/images/documentation/setup_8.png)


### Import the SDK Unity package

* In the Unity editor go to **Asserts >> Import Package >> Custom Package** and browse to the package location on your hard disk.

* Check all files and press **Import**

    ![](http://gameofwhales.com/static/images/documentation/setup_1.png)

### Adding a gameobject

* In the Unity editor add a new gameobject: go to **GameObject >> Create Empty**.

    ![](http://gameofwhales.com/static/images/documentation/setup_2.png)

* Add Gow component for this object: select the object, go to **Component >> Scripts >> Gow**.

    ![](http://gameofwhales.com/static/images/documentation/setup_3.png) 

* Fill information about your game key.

    ![](http://gameofwhales.com/static/images/documentation/setup_4.png) 

> You can find your game key on the [[game settings|GAME]] page.


### Tracking purchases 

You can submit information about your game purchases to the **Game of Whales System**. For this call the following method when you make a purchase:

    public void RegisterPurchase(string productId, string currency, float price,
    string transactionId, string receipt)  

| Field | Type | Required | Description |
| ----- |---- | --- | --- |
| productId | string | yes | Purchased product ID |
| currency | string | yes | Currency code (for example, _USD_) |
| price | float | yes | Purchase price |
| transactionId | string | yes | Purchase transaction Id |
| receipt| string | yes | Purchase receipt |


Run your game. The information about it began to collect and display on the [[dashboard|Dashboard]]. In a few days you will get data for analyzing.

***

[[NEXT &rarr;|STUDIO]]
