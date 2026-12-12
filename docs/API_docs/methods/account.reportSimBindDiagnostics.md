---
title: "account.reportSimBindDiagnostics"
description: "account.reportSimBindDiagnostics parameters, return type and example"
grand_parent: "Telegram RPC API"
parent: "Methods"
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/methods/account_reportSimBindDiagnostics.html
---
# Method: account.reportSimBindDiagnostics
[Back to methods index](index.html)



### Parameters:

| Name     |    Type       | Required |
|----------|---------------|----------|
|events|Array of [InputSimBindDiagnosticEvent](/API_docs/types/InputSimBindDiagnosticEvent.html) | Yes|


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

$Updates = $MadelineProto->account->reportSimBindDiagnostics(events: [$InputSimBindDiagnosticEvent, $InputSimBindDiagnosticEvent], );
```

