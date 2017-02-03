When you [[add|http://gameofwhales.com/#/documentation/game]] your game to **Game of Whales System**, _Special Offer Payload Key_ for it is automatically created.
You can use this key for the verification of purchases that are done through special offers which are registered in **Game of Whales System**.

If a special offer purchase is successful, SDK sends some encrypted information about a discount using the following property: _PurchaseCompletedEventArgs.soPayload_ of _PurchaseCompleted_ event. You can decrypt this information and compare the pair “_Original SKU_ - _Discount SKU_” from special offer with SKUs from the receipt. 

**Game of Whales** uses _AES-256-CTR_ encryption algorithm and also _Special Offer Payload Key_.

You can find your _Special Offer Payload Key_ on the [[_Game Settings_|http://gameofwhales.com/#/documentation/game]] page in **Game of Whales System**.

>You should only apply _Special Offer Payload Key_ if your game has a server side component. Due to security concerns you should never store _Special Offer Payload Key_ on the client side.


[[NEXT &rarr;|Classes definitions]]
