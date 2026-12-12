---
title: "feed.hiddenChannels"
description: "feed.hiddenChannels attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/feed_hiddenChannels.html
---
# Constructor: feed.hiddenChannels  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|count|[int](/API_docs/types/int.html) | Yes|
|items|Array of [feed.HiddenChannel](/API_docs/constructors/feed.HiddenChannel.html) | Yes|
|chats|Array of [Chat](/API_docs/types/Chat.html) | Yes|
|users|Array of [User](/API_docs/types/User.html) | Yes|
|next\_offset|[string](/API_docs/types/string.html) | Yes|



### Type: [feed.HiddenChannels](/API_docs/types/feed.HiddenChannels.html)


### Example:

```
$feed_hiddenChannels = ['_' => 'feed.hiddenChannels', 'count' => int, 'items' => [feed.HiddenChannel, feed.HiddenChannel], 'chats' => [Chat, Chat], 'users' => [User, User], 'next_offset' => 'string'];
```  
