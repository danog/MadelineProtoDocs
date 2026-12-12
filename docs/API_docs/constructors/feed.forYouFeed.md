---
title: "feed.forYouFeed"
description: "feed.forYouFeed attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/feed_forYouFeed.html
---
# Constructor: feed.forYouFeed  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|items|Array of [FeedItem](/API_docs/types/FeedItem.html) | Yes|
|chats|Array of [Chat](/API_docs/types/Chat.html) | Yes|
|users|Array of [User](/API_docs/types/User.html) | Yes|
|recommendation\_id|[long](/API_docs/types/long.html) | Optional|



### Type: [feed.ForYouFeed](/API_docs/types/feed.ForYouFeed.html)


### Example:

```
$feed_forYouFeed = ['_' => 'feed.forYouFeed', 'items' => [FeedItem, FeedItem], 'chats' => [Chat, Chat], 'users' => [User, User], 'recommendation_id' => long];
```  
