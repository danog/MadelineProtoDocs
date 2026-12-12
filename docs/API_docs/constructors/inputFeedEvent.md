---
title: "inputFeedEvent"
description: "inputFeedEvent attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: inputFeedEvent  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|peer|[Username, chat ID, Update, Message or InputPeer](/API_docs/types/InputPeer.html) | Optional|
|msg\_id|[int](/API_docs/types/int.html) | Yes|
|action|[string](/API_docs/types/string.html) | Yes|
|surface|[string](/API_docs/types/string.html) | Yes|
|recommendation\_id|[long](/API_docs/types/long.html) | Optional|
|recommendation\_rank|[int](/API_docs/types/int.html) | Optional|
|recommendation\_role|[string](/API_docs/types/string.html) | Optional|
|kind|[string](/API_docs/types/string.html) | Optional|
|duration\_ms|[int](/API_docs/types/int.html) | Optional|
|event\_time|[int](/API_docs/types/int.html) | Optional|



### Type: [InputFeedEvent](/API_docs/types/InputFeedEvent.html)


### Example:

```
$inputFeedEvent = ['_' => 'inputFeedEvent', 'peer' => InputPeer, 'msg_id' => int, 'action' => 'string', 'surface' => 'string', 'recommendation_id' => long, 'recommendation_rank' => int, 'recommendation_role' => 'string', 'kind' => 'string', 'duration_ms' => int, 'event_time' => int];
```  
