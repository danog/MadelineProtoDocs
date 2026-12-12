---
title: "wallet.unstake"
description: "wallet.unstake parameters, return type and example"
grand_parent: "Telegram RPC API"
parent: "Methods"
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/methods/wallet_unstake.html
---
# Method: wallet.unstake
[Back to methods index](index.html)



### Parameters:

| Name     |    Type       | Required |
|----------|---------------|----------|
|withdraw\_all|[Bool](/API_docs/types/Bool.html) | Optional|
|amount|[long](/API_docs/types/long.html) | Yes|


### Return type: [wallet.StakingPrepared](/API_docs/types/wallet.StakingPrepared.html)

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

$wallet_StakingPrepared = $MadelineProto->wallet->unstake(withdraw_all: $Bool, amount: $long, );
```

