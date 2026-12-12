---
title: "feed.feedMessages"
description: "feed.feedMessages attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/feed_feedMessages.html
---
# Constructor: feed.feedMessages  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|settings|[FeedSettings](/API_docs/types/FeedSettings.html) | Yes|
|max\_position|[FeedPosition](/API_docs/types/FeedPosition.html) | Optional|
|min\_position|[FeedPosition](/API_docs/types/FeedPosition.html) | Optional|
|read\_max\_position|[FeedPosition](/API_docs/types/FeedPosition.html) | Optional|
|messages|Array of [Message](/API_docs/types/Message.html) | Yes|
|chats|Array of [Chat](/API_docs/types/Chat.html) | Yes|
|users|Array of [User](/API_docs/types/User.html) | Yes|



### Type: [feed.FeedMessages](/API_docs/types/feed.FeedMessages.html)


### Example:

```
$feed_feedMessages = ['_' => 'feed.feedMessages', 'settings' => FeedSettings, 'max_position' => FeedPosition, 'min_position' => FeedPosition, 'read_max_position' => FeedPosition, 'messages' => [Message, Message], 'chats' => [Chat, Chat], 'users' => [User, User]];
```  
