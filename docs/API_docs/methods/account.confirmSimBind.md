---
title: "account.confirmSimBind"
description: "account.confirmSimBind parameters, return type and example"
grand_parent: "Telegram RPC API"
parent: "Methods"
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/methods/account_confirmSimBind.html
---
# Method: account.confirmSimBind
[Back to methods index](index.html)



### Parameters:

| Name     |    Type       | Required |
|----------|---------------|----------|
|phone\_code\_hash|[string](/API_docs/types/string.html) | Optional|
|phone\_code|[string](/API_docs/types/string.html) | Optional|
|sim|[InputSimInfo](/API_docs/types/InputSimInfo.html) | Optional|
|status|[InputSimStatus](/API_docs/types/InputSimStatus.html) | Optional|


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

$Updates = $MadelineProto->account->confirmSimBind(phone_code_hash: 'string', phone_code: 'string', sim: $InputSimInfo, status: $InputSimStatus, );
```

