---
title: "payments.getUnlistedStarGifts"
description: "payments.getUnlistedStarGifts parameters, return type and example"
grand_parent: "Telegram RPC API"
parent: "Methods"
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/methods/payments_getUnlistedStarGifts.html
---
# Method: payments.getUnlistedStarGifts
[Back to methods index](index.html)



### Parameters:

| Name     |    Type       | Required |
|----------|---------------|----------|
|offerable|[Bool](/API_docs/types/Bool.html) | Optional|
|gift\_ids|Array of [long](/API_docs/types/long.html) | Yes|
|attributes|Array of [StarGiftAttributeId](/API_docs/types/StarGiftAttributeId.html) | Optional|
|gift\_num|[int](/API_docs/types/int.html) | Optional|
|offset|[string](/API_docs/types/string.html) | Optional|
|limit|[int](/API_docs/types/int.html) | Optional|


### Return type: [payments.UnlistedStarGifts](/API_docs/types/payments.UnlistedStarGifts.html)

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

$payments_UnlistedStarGifts = $MadelineProto->payments->getUnlistedStarGifts(offerable: $Bool, gift_ids: [$long, $long], attributes: [$StarGiftAttributeId, $StarGiftAttributeId], gift_num: $int, offset: 'string', limit: $int, );
```

