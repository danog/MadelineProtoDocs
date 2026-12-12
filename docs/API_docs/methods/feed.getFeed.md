---
title: "feed.getFeed"
description: "feed.getFeed parameters, return type and example"
grand_parent: "Telegram RPC API"
parent: "Methods"
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/methods/feed_getFeed.html
---
# Method: feed.getFeed
[Back to methods index](index.html)



### Parameters:

| Name     |    Type       | Required |
|----------|---------------|----------|
|offset\_to\_max\_read|[Bool](/API_docs/types/Bool.html) | Optional|
|filter\_id|[int](/API_docs/types/int.html) | Optional|
|settings|[FeedSourcesSettings](/API_docs/types/FeedSourcesSettings.html) | Optional|
|offset\_position|[FeedPosition](/API_docs/types/FeedPosition.html) | Optional|
|add\_offset|[int](/API_docs/types/int.html) | Optional|
|limit|[int](/API_docs/types/int.html) | Optional|
|max\_position|[FeedPosition](/API_docs/types/FeedPosition.html) | Optional|
|min\_position|[FeedPosition](/API_docs/types/FeedPosition.html) | Optional|
|hash|Array of [long\|string](/API_docs/types/long\|string.html) | Optional|


### Return type: [feed.FeedMessages](/API_docs/types/feed.FeedMessages.html)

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

$feed_FeedMessages = $MadelineProto->feed->getFeed(offset_to_max_read: $Bool, filter_id: $int, settings: $FeedSourcesSettings, offset_position: $FeedPosition, add_offset: $int, limit: $int, max_position: $FeedPosition, min_position: $FeedPosition, hash: [$long\|string, $long\|string], );
```

