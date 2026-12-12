---
title: "botProfileWidget"
description: "botProfileWidget attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: botProfileWidget  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|can\_query|[Bool](/API_docs/types/Bool.html) | Optional|
|background\_query|[Bool](/API_docs/types/Bool.html) | Optional|
|payload|[bytes](/API_docs/types/bytes.html) | Yes|
|public\_data|[string](/API_docs/types/string.html) | Optional|
|public\_data\_hash|[long](/API_docs/types/long.html) | Optional|
|chat\_data|[string](/API_docs/types/string.html) | Optional|



### Type: [BotProfileWidget](/API_docs/types/BotProfileWidget.html)


### Example:

```
$botProfileWidget = ['_' => 'botProfileWidget', 'can_query' => Bool, 'background_query' => Bool, 'payload' => 'bytes', 'public_data' => 'string', 'public_data_hash' => long, 'chat_data' => 'string'];
```  
