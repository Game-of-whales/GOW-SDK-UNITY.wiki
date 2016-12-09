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
| Field | Type | Required | Returned | Description |
| ----- |---- | --- | --- |--- |
| productId | string | yes | no | Purchased product ID |
| product | Product | yes | no | Purchased product |
| replacement | Replacement | no | yes | A special offer with lowest price |


>After the unity package import you can find example of **Game of Whales System** sdk use in the following folder: **Plugins** >> **GameOfWhales** >> **Example**.

Run your game. The information about it began to be collected and displayed on the [[dashboard|http://gameofwhales.com/#/documentation/dashboard]]. In a few days you will get data for analyzing.

***