---
title: "agent.providerKey"
description: "agent.providerKey attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/agent_providerKey.html
---
# Constructor: agent.providerKey  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|provider|[string](/API_docs/types/string.html) | Yes|
|key\_last4|[string](/API_docs/types/string.html) | Yes|
|date\_connected|[int](/API_docs/types/int.html) | Yes|



### Type: [agent.ProviderKey](/API_docs/types/agent.ProviderKey.html)


### Example:

```
$agent_providerKey = ['_' => 'agent.providerKey', 'provider' => 'string', 'key_last4' => 'string', 'date_connected' => int];
```  
