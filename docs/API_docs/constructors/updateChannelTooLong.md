---
title: "updateChannelTooLong"
description: "There are new updates in the specified channel, the client must fetch them."
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: updateChannelTooLong  
[Back to constructors index](/API_docs/constructors/index.html)



There are new updates in the specified channel, the client must fetch them.  
If the difference is too long or if the channel isn't currently in the states, start fetching from the specified pts.

### Attributes:

| Name     |    Type       | Required | Description |
|----------|---------------|----------|-------------|
|channel\_id|[long](/API_docs/types/long.html) | Yes|The channel|
|pts|[int](/API_docs/types/int.html) | Optional|The [PTS](https://core.telegram.org/api/updates).|
|last\_msg\_id|[int](/API_docs/types/int.html) | Optional|
|last\_msg\_date|[int](/API_docs/types/int.html) | Optional|
|last\_message|[Message](/API_docs/types/Message.html) | Optional|
|read\_inbox\_max\_id|[int](/API_docs/types/int.html) | Optional|
|read\_outbox\_max\_id|[int](/API_docs/types/int.html) | Optional|



### Type: [Update](/API_docs/types/Update.html)


### Example:

```
$updateChannelTooLong = ['_' => 'updateChannelTooLong', 'channel_id' => long, 'pts' => int, 'last_msg_id' => int, 'last_msg_date' => int, 'last_message' => Message, 'read_inbox_max_id' => int, 'read_outbox_max_id' => int];
```  
