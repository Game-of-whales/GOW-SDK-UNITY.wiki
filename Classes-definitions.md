> This article is actual for unity SDK 1.0.12 or less. To get documentation about next versions go [[here|Download&Setup]]. 

### SpecialOffers.Definition class
Special product definition

**fields**

| Field | Description |
| ----- |---- |
| public readonly string _id_| id of product definition |
| public readonly string _title_ | product's title |
| public readonly string _description_ | product's description |
| public readonly Dictionary<string, string> _skus;_ | accordance between discount and original SKUs |
| public readonly System.DateTime _activatedAt_ | activation time (timestamp) |
| public readonly System.DateTime _dateTo_ | expiry date of the special offer |
| public readonly float _activation_ | the number of hours for special offer activation |
| public readonly System.DateTime _finishAt_ | expiry date of the special offer |
| public readonly string _soPayload_ | special offer's payload |

**methods**

| Field | Description |
| ----- |---- |
| public IEnumerable<string> _GetIds()_ | get all ids of special offer (original and discount)|
| public bool _IsExpired()_ | is special offer expired |
| public bool _IsActive()_ | SKUs is not null and not expired |


### SpecialOffers.Replacement class

Replacement for original SKU

**fields**

| Field | Description |
| ----- |---- |
| public readonly Definition _definition_ | replacement definition |
| public readonly string _sku_ | discount SKU |
| public readonly Product _product_ | discount product |
| public readonly float _price_ | discount price |
| public readonly string _originalSku_ | original SKU |
| public readonly Product _originalProduct_ | original product |
| public readonly float _originalPrice_ | original product price |