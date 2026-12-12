---
title: "updateReadFeed"
description: "updateReadFeed attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: updateReadFeed  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|filter\_id|[int](/API_docs/types/int.html) | Yes|
|max\_position|[FeedPosition](/API_docs/types/FeedPosition.html) | Yes|
|unread\_count|[int](/API_docs/types/int.html) | Optional|
|unread\_muted\_count|[int](/API_docs/types/int.html) | Optional|



### Type: [Update](/API_docs/types/Update.html)


### Example:

```
$updateReadFeed = ['_' => 'updateReadFeed', 'filter_id' => int, 'max_position' => FeedPosition, 'unread_count' => int, 'unread_muted_count' => int];
```  
