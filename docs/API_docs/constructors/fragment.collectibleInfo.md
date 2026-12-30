---
title: "fragment.collectibleInfo"
description: "Info about a fragment collectible."
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/fragment_collectibleInfo.html
---
# Constructor: fragment.collectibleInfo  
[Back to constructors index](/API_docs/constructors/index.html)



Info about a [fragment collectible](https://core.telegram.org/api/fragment).

### Attributes:

| Name     |    Type       | Required | Description |
|----------|---------------|----------|-------------|
|bot\_allowed|[Bool](/API_docs/types/Bool.html) | Optional|
|is\_assigned\_to\_my\_wallet|[Bool](/API_docs/types/Bool.html) | Optional|
|backdrop|[ShareThemeBackdropOption](/API_docs/types/ShareThemeBackdropOption.html) | Optional|
|assigned\_to|[Peer](/API_docs/types/Peer.html) | Optional|
|owner\_address|[string](/API_docs/types/string.html) | Optional|
|purchase\_date|[int](/API_docs/types/int.html) | Yes|Purchase date (unixtime)|
|currency|[string](/API_docs/types/string.html) | Yes|Three-letter ISO 4217 [currency](https://core.telegram.org/bots/payments#supported-currencies) code for `amount`|
|amount|[long](/API_docs/types/long.html) | Yes|Total price in the smallest units of the currency (integer, not float/double). For example, for a price of `US$ 1.45` pass `amount = 145`. See the exp parameter in [currencies.json](https://core.telegram.org/bots/payments/currencies.json), it shows the number of digits past the decimal point for each currency (2 for the majority of currencies).|
|crypto\_currency|[string](/API_docs/types/string.html) | Yes|Cryptocurrency name.|
|crypto\_amount|[long](/API_docs/types/long.html) | Yes|Price, in the smallest units of the cryptocurrency.|
|url|[string](/API_docs/types/string.html) | Yes|[Fragment](https://fragment.com) URL with more info about the collectible|
|chats|Array of [Chat](/API_docs/types/Chat.html) | Yes|
|users|Array of [User](/API_docs/types/User.html) | Yes|



### Type: [fragment.CollectibleInfo](/API_docs/types/fragment.CollectibleInfo.html)


### Example:

```
$fragment_collectibleInfo = ['_' => 'fragment.collectibleInfo', 'bot_allowed' => Bool, 'is_assigned_to_my_wallet' => Bool, 'backdrop' => ShareThemeBackdropOption, 'assigned_to' => Peer, 'owner_address' => 'string', 'purchase_date' => int, 'currency' => 'string', 'amount' => long, 'crypto_currency' => 'string', 'crypto_amount' => long, 'url' => 'string', 'chats' => [Chat, Chat], 'users' => [User, User]];
```  
