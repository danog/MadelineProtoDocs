---
title: "bots.setBotSettings"
description: "bots.setBotSettings parameters, return type and example"
grand_parent: "Telegram RPC API"
parent: "Methods"
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/methods/bots_setBotSettings.html
---
# Method: bots.setBotSettings
[Back to methods index](index.html)



### Parameters:

| Name     |    Type       | Required |
|----------|---------------|----------|
|bot|[Username, chat ID, Update, Message or InputUser](/API_docs/types/InputUser.html) | Optional|
|inline\_mode|[Bool](/API_docs/types/Bool.html) | Optional|
|inline\_placeholder|[string](/API_docs/types/string.html) | Optional|
|inline\_geo|[Bool](/API_docs/types/Bool.html) | Optional|
|inline\_feedback|[int](/API_docs/types/int.html) | Optional|
|nochats|[Bool](/API_docs/types/Bool.html) | Optional|
|chat\_history|[Bool](/API_docs/types/Bool.html) | Optional|
|business|[Bool](/API_docs/types/Bool.html) | Optional|
|can\_manage\_bots|[Bool](/API_docs/types/Bool.html) | Optional|
|guestchat|[Bool](/API_docs/types/Bool.html) | Optional|
|guard|[Bool](/API_docs/types/Bool.html) | Optional|
|forum\_view|[Bool](/API_docs/types/Bool.html) | Optional|
|forum\_can\_manage\_topics|[Bool](/API_docs/types/Bool.html) | Optional|
|forum\_sidebar|[Bool](/API_docs/types/Bool.html) | Optional|
|bot\_to\_bot\_communication\_mode|[Bool](/API_docs/types/Bool.html) | Optional|
|callback\_mode|[string](/API_docs/types/string.html) | Optional|


### Return type: [User](/API_docs/types/User.html)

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

$User = $MadelineProto->bots->setBotSettings(bot: $InputUser, inline_mode: $Bool, inline_placeholder: 'string', inline_geo: $Bool, inline_feedback: $int, nochats: $Bool, chat_history: $Bool, business: $Bool, can_manage_bots: $Bool, guestchat: $Bool, guard: $Bool, forum_view: $Bool, forum_can_manage_topics: $Bool, forum_sidebar: $Bool, bot_to_bot_communication_mode: $Bool, callback_mode: 'string', );
```

