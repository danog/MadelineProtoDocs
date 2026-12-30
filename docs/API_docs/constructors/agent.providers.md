---
title: "agent.providers"
description: "agent.providers attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/agent_providers.html
---
# Constructor: agent.providers  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|hash|[long](/API_docs/types/long.html) | Yes|
|providers|Array of [agent.Provider](/API_docs/constructors/agent.Provider.html) | Yes|



### Type: [agent.Providers](/API_docs/types/agent.Providers.html)


### Example:

```
$agent_providers = ['_' => 'agent.providers', 'hash' => long, 'providers' => [agent.Provider, agent.Provider]];
```  
