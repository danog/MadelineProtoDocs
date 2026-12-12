---
title: "inputFeedPost"
description: "inputFeedPost attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: inputFeedPost  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|peer|[Username, chat ID, Update, Message or InputPeer](/API_docs/types/InputPeer.html) | Optional|
|msg\_id|[int](/API_docs/types/int.html) | Yes|



### Type: [InputFeedPost](/API_docs/types/InputFeedPost.html)


### Example:

```
$inputFeedPost = ['_' => 'inputFeedPost', 'peer' => InputPeer, 'msg_id' => int];
```  
