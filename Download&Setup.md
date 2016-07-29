### Download

* _Game of Whales Unity SDK_ is avaliable as an Unity Package. Download the Unity SDK Package from our [website] 
(http://liara.gameofwhales.com/#/). You can also download the SDK Package directly from this [repository] (https://github.com/Game-of-whales/GOW-SDK-UNITY) (press **Clone and Download**, then press **Download ZIP**).

    > _Game of Whales Unity SDK_ is avaliable only for **Unity 5**.


### Preparing to import

* Head over [here](http://liara.gameofwhales.com/#/), have a short registration, [[register|GAME]] your game and get your game key.


* In the Unity editor enable the _In-App Purchasing_ service. If you have this services enabled, just skip to next step. 

    >To enable the service go to **Window >> Services**, click _In-App Purchasing_, answer the question about age requirements, press **Enable** on the next step, after that press **Import**. After that you can see _UnityPurchasing_ folder in _Project_ window. 

    > ![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/setup_5.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/setup_9.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/setup_6.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/setup_7.png)
![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/setup_8.png)


### Import the SDK Unity package

* In the Unity editor go to **Asserts >> Import Package >> Custom Package** and browse to the package location on your hard disk.

* Check all files and press **Import**

    ![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/setup_1.png)

### Adding a gameobject

* In the Unity editor add a new gameobject: go to **GameObject >> Create Empty**.

    ![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/setup_2.png)

* Add Gow component for this object: select the object, go to **Component >> Scripts >> Gow**.

    ![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/setup_3.png) 

* Fill information about your game key.

    ![](https://github.com/Game-of-whales/GOW-SDK-UNITY/blob/master/docs/setup_4.png) 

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
