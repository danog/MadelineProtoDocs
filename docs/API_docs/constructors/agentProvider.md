---
title: "agentProvider"
description: "agentProvider attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: agentProvider  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|models\_searchable|[Bool](/API_docs/types/Bool.html) | Optional|
|id|[string](/API_docs/types/string.html) | Yes|
|title|[string](/API_docs/types/string.html) | Yes|
|vendor|[string](/API_docs/types/string.html) | Yes|
|key\_url|[string](/API_docs/types/string.html) | Yes|
|icon\_emoji\_id|[long](/API_docs/types/long.html) | Optional|



### Type: [agent.Provider](/API_docs/types/agent.Provider.html)


### Example:

```
$agentProvider = ['_' => 'agentProvider', 'models_searchable' => Bool, 'id' => 'string', 'title' => 'string', 'vendor' => 'string', 'key_url' => 'string', 'icon_emoji_id' => long];
```  
