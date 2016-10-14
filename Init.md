### Initialization system

In order to start working with the **Game of Whales System** you should initialize it. For this call the following method of class _GameOfWhales.Gow_:

    public static void Init(string[] productIds= null, IStoreListener customStoreListener=null)
    public static void Init(ConfigurationBuilder configurationBuilder, IStoreListener customStoreListener=null)

| Field | Type | Required | Description |
| ----- |---- | --- | --- |
| productIds | Array of strings | no | Array of purchased products ID |
| customStoreListener | IStoreListener | no | You are using an instance of StoreListener that processes purchasing related events|
| configurationBuilder | ConfigurationBuilder | yes | Unity IAP configuration |

Run your game. The information about it began to be collected and displayed on the [[dashboard|http://liara.gameofwhales.com/#/documentation/dashboard]]. In a few days you will get data for analyzing.

***

[[NEXT &rarr;|Purchases]]