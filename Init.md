> This article is actual for unity SDK 1.0.12 or less. To get documentation about next versions go [[here|Download&Setup]]. 

### Initialization system

On the previous steps, we added the SDK to a project and made a connection to gameofwhales.com. Now we are ready to init the SDK in code.

SDK implemented as a middleware and working on UnityPurchasing system. In order to start working with the **Game of Whales** you should initialize it. To do so, call the following method of class _GameOfWhales.Gow_:

If you already have a purchasing system, you can use the following method. A method gets your configurationBuilder and  IStoreListener implementation. The Method asking gameofwhales.com for an additional special offer. Next, the method does the UnityPurchasing initialization, so no need to call the UnityPurchasing.Initialize(), our SDK will do it.

```C#
public static void Init(ConfigurationBuilder configurationBuilder, 
                              IStoreListener customStoreListener=null)
```
If you don't have a purchasing system yet, the other and more simple initialization method might interest you. The method implements simple initialization by a product list, so you can control your purchases via optional IStoreListener implementation:

```C#
public static void Init(string[] productIds=null, 
                  IStoreListener customStoreListener=null)
```

| Field | Type | Required | Description |
| ----- |---- | --- | --- |
| productIds | Array of strings | no | Array of purchased products ID |
| customStoreListener | IStoreListener | no | An instance of StoreListener that processes purchasing related events|
| configurationBuilder | ConfigurationBuilder | yes | Unity IAP configuration |


**For example**, your call can look like this:

```C#
void Start() {
  //subscribe for finish initialization event
  Gow.Initialized += Initialized;
  //loading product list from resources
  var products = _infos.Select(i => i.name).ToArray();
  //init GOW SDK
  Gow.Init(products);
}
```

This kind of initialization makes purchases reporting to **Game of Whales** automatic. If you would like to report purchases to GOW by yourself, you may use the initialization method without passing any parameters (this option available on unity SDK 1.0.9 and up):

```C#
public static void Init()
```

You can report purchases as follows:

```C#
PurchaseProcessingResult IStoreListener.ProcessPurchase(PurchaseEventArgs e)
        {
            //Report purchase to GOW
            Gow.ReportPurchase(e);
            return PurchaseProcessingResult.Complete;
        }
```

>After the unity package import you can find code examples in the following folder: **Plugins** >> **GameOfWhales** >> **Examples**.  

Run your game. The information about it began to be collected and displayed on the [[dashboard|http://gameofwhales.com/#/documentation/dashboard]]. In a few days, you will get data for analyzing.

***

[[NEXT &rarr;|Subscribe to push notifications]]