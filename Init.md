### Initialization system

Previous steps we added SDK to project, and made connection to gameofwhales.com. Now we are ready to init SDK in code. 

SDK implemented like middleware and working on UnityPurchasing system. In order to start working with the **Game of Whales** you should initialize it. For this call the following method of class _GameOfWhales.Gow_:

If you already have purchasing system, you can use following method. Method get your configurationBuilder and your IStoreListener implementation. Method asking gameofwhales.com for additional special offer. Next, method do UnityPurchasing initialization. So, no need to do call UnityPurchasing.Initialize(), our SDK will make it automatically:
```C#
public static void Init(ConfigurationBuilder configurationBuilder, 
                              IStoreListener customStoreListener=null)
```

If you don't have purchasing system yet, other, more simple initialization method may interest you. Method implements simple initialization by product list. You can control your purchases via optional IStoreListener implementation:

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

These kinds of initialization provide to report on purchases to <b>Game of Whales</b> automatically. If you want to report on purchases just by yourself, you may use initialization method without parameters (it is available since unity sdk 1.0.9):

```C#
public static void Init()
```

You can report on purchases as follows:

```C#
PurchaseProcessingResult IStoreListener.ProcessPurchase(PurchaseEventArgs e)
        {
            //Report purchase to GOW
            Gow.ReportPurchase(e);
            if (PurchaseCompleted != null) {
                PurchaseCompleted(e);
            }
            return PurchaseProcessingResult.Complete;
        }
```

>After the unity package import you can find code examples in the following folder: **Plugins** >> **GameOfWhales** >> **Examples**.  

Run your game. The information about it began to be collected and displayed on the [[dashboard|http://gameofwhales.com/#/documentation/dashboard]]. In a few days you will get data for analyzing.

***

[[NEXT &rarr;|Subscribe to push notifications]]