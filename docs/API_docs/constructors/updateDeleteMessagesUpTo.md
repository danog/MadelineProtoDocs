---
title: "updateDeleteMessagesUpTo"
description: "updateDeleteMessagesUpTo attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: updateDeleteMessagesUpTo  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|peer|[long](/API_docs/types/long.html) | Yes|
|top\_msg\_id|[int](/API_docs/types/int.html) | Optional|
|max\_id|[int](/API_docs/types/int.html) | Yes|
|pts|[int](/API_docs/types/int.html) | Yes|
|pts\_count|[int](/API_docs/types/int.html) | Yes|



### Type: [Update](/API_docs/types/Update.html)


### Example:

```
$updateDeleteMessagesUpTo = ['_' => 'updateDeleteMessagesUpTo', 'peer' => long, 'top_msg_id' => int, 'max_id' => int, 'pts' => int, 'pts_count' => int];
```  
