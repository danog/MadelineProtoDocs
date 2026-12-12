---
title: "feed.translatePosts"
description: "feed.translatePosts parameters, return type and example"
grand_parent: "Telegram RPC API"
parent: "Methods"
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/methods/feed_translatePosts.html
---
# Method: feed.translatePosts
[Back to methods index](index.html)



### Parameters:

| Name     |    Type       | Required |
|----------|---------------|----------|
|posts|Array of [InputFeedPost](/API_docs/types/InputFeedPost.html) | Yes|
|to\_lang|[string](/API_docs/types/string.html) | Optional|


### Return type: [messages.TranslatedText](/API_docs/types/messages.TranslatedText.html)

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

$messages_TranslatedText = $MadelineProto->feed->translatePosts(posts: [$InputFeedPost, $InputFeedPost], to_lang: 'string', );
```

