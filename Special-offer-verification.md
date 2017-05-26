> This article is actual for unity SDK 1.0.12 or less. To get documentation about next versions go [[here|Download&Setup]]. 

When you [[add|http://gameofwhales.com/#/documentation/game]] your game to Game of Whales, a _Special Offer Payload Key_ is automatically created. 
You can use this key for the verification of purchases that made through special offers in**Game of Whales**.

If a special offer purchase is successful, the SDK sends encrypted information about a discount using the following property: _PurchaseCompletedEventArgs.soPayload_ of the _PurchaseCompleted_ event. You can decrypt this information and compare the pair “Original SKU - Discount SKU” from a special offer with SKUs from the receipt. 

**Game of Whales** uses _AES-256-CTR_ encryption algorithm and also _Special Offer Payload Key_ as a key.

You can find your _Special Offer Payload Key_ on the [[Game Settings|http://gameofwhales.com/#/documentation/game]] page in **Game of Whales**.

>You should only apply _Special Offer Payload Key_ if your game has a server side component. Due to security concerns, you should never store _Special Offer Payload Key_ on the client side.


***

[[NEXT &rarr;|Classes definitions]]
