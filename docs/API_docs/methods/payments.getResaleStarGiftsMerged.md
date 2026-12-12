---
title: "payments.getResaleStarGiftsMerged"
description: "payments.getResaleStarGiftsMerged parameters, return type and example"
grand_parent: "Telegram RPC API"
parent: "Methods"
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/methods/payments_getResaleStarGiftsMerged.html
---
# Method: payments.getResaleStarGiftsMerged
[Back to methods index](index.html)



### Parameters:

| Name     |    Type       | Required |
|----------|---------------|----------|
|sort\_by\_price|[Bool](/API_docs/types/Bool.html) | Optional|
|sort\_by\_num|[Bool](/API_docs/types/Bool.html) | Optional|
|sort\_desc|[Bool](/API_docs/types/Bool.html) | Optional|
|stars\_only|[Bool](/API_docs/types/Bool.html) | Optional|
|ton\_only|[Bool](/API_docs/types/Bool.html) | Optional|
|attributes\_hash|[long](/API_docs/types/long.html) | Optional|
|gift\_ids|Array of [long](/API_docs/types/long.html) | Yes|
|attributes|Array of [StarGiftAttributeId](/API_docs/types/StarGiftAttributeId.html) | Optional|
|query|[string](/API_docs/types/string.html) | Optional|
|offset|[string](/API_docs/types/string.html) | Optional|
|limit|[int](/API_docs/types/int.html) | Optional|


### Return type: [payments.ResaleStarGifts](/API_docs/types/payments.ResaleStarGifts.html)

### Can users use this method: **YES**


### Can bots use this method: **YES**


### Can bots use this method over a business connection with the `businessConnectionId` flag: **NO**


### MadelineProto Example ([now async for huge speed and parallelism!](https://docs.madelineproto.xyz/docs/ASYNC.html)):


```php
if (!file_exists('madeline.php')) {
    copy('https://phar.madelineproto.xyz/madeline.php', 'madeline.php');
}
include 'madeline.php';

$MadelineProto = new \danog\MadelineProto\API('session.madeline');
$MadelineProto->start();

$payments_ResaleStarGifts = $MadelineProto->payments->getResaleStarGiftsMerged(sort_by_price: $Bool, sort_by_num: $Bool, sort_desc: $Bool, stars_only: $Bool, ton_only: $Bool, attributes_hash: $long, gift_ids: [$long, $long], attributes: [$StarGiftAttributeId, $StarGiftAttributeId], query: 'string', offset: 'string', limit: $int, );
```

