### Tracking purchases 

You can submit information about your game purchases to the **Game of Whales System**. For this call the following method when you make a purchase:
```C#
public static void Buy(string productId)
public static void Buy(Product product)
public static void Buy(SpecialOffers.Replacement replacement)
```
| Field | Type | Required | Description |
| ----- |---- | --- | --- |
| productId | string | yes | Purchased product ID |
| product | Product | yes | Purchased product |
| replacement | SpecialOffers.Replacement | yes | Product's replacement. To get available replacements you should use _GetReplacements_ method |

**For example:**
```C#
public void OnClick() {
			AudioSource.PlayClipAtPoint(_tap, Vector3.zero);

			if (_replacement != null) {

				Gow.Buy(_replacement);
			
           } else {
				
                Gow.Buy(info.name);

			}
		}

```


```C#
public static SpecialOffers.Replacement GetReplacement(Product product)
public static SpecialOffers.Replacement GetReplacement(string productId)
```
| Field | Type | Required | Returned | Description |
| ----- |---- | --- | --- |--- |
| productId | string | yes | no | Purchased product ID |
| product | Product | yes | no | Purchased product |
| replacement | Replacement | no | yes | A special offer with lowest price |

**For example:**
```C#
public void UpdateView() {
			if (!info)
				return;
			_coins.text = info.coins.ToString();
			_price.text = "$" + info.price.ToString();
			_icon.sprite = info.icon;
			_so.enabled = false;
		
			_replacement = Gow.GetReplacement(info.name);
			
            if (_replacement != null) {
				Debug.Log("Best price");
				_so.enabled = true;
				price.text = "$" + replacement.price.ToString("#.##");
			}
		}
```


All special offers are delivered on the login event. To get special offers at another time you should add the following method to the appropriate part of your application.     

```C#
public static void GetSpecialOffers(System.Action<string> failed)
```
| Field | Type | Required | Description |
| ----- |---- | --- | --- |
| failed | System.Action | yes | Action for failed callback |


**For example:**
```C#
public void GetSpecialOffers() {
            Gow.GetSpecialOffers(error => { });
        }
```

After successful _GetSpecialOffers()_, _Gow.Initialized_ method will be called. So if you need to get information about successful calls of _GetSpecialOffers()_ method, you should subscribe to _Gow.Initialized_ event. If _GetSpecialOffers()_ call fails then fail callback is called. 

>After the unity package import you can find code example in the following folder: **Plugins** >> **GameOfWhales** >> **Example**.   

Run your game. The information about it began to be collected and displayed on the [[dashboard|http://gameofwhales.com/#/documentation/dashboard]]. In a few days you will get data for analyzing.

***

[[NEXT &rarr;|Special offer verification]]