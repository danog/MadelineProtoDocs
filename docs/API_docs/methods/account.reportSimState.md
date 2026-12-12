---
title: "account.reportSimState"
description: "account.reportSimState parameters, return type and example"
grand_parent: "Telegram RPC API"
parent: "Methods"
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/methods/account_reportSimState.html
---
# Method: account.reportSimState
[Back to methods index](index.html)



### Parameters:

| Name     |    Type       | Required |
|----------|---------------|----------|
|sim\_present|[Bool](/API_docs/types/Bool.html) | Optional|
|sim\_changed|[Bool](/API_docs/types/Bool.html) | Optional|
|sim|[InputSimInfo](/API_docs/types/InputSimInfo.html) | Optional|


### Return type: [Updates](/API_docs/types/Updates.html)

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

$Updates = $MadelineProto->account->reportSimState(sim_present: $Bool, sim_changed: $Bool, sim: $InputSimInfo, );
```

