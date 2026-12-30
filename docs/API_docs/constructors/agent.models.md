---
title: "agent.models"
description: "agent.models attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/agent_models.html
---
# Constructor: agent.models  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|models|Array of [agent.Model](/API_docs/constructors/agent.Model.html) | Yes|
|next\_offset|[string](/API_docs/types/string.html) | Optional|



### Type: [agent.Models](/API_docs/types/agent.Models.html)


### Example:

```
$agent_models = ['_' => 'agent.models', 'models' => [agent.Model, agent.Model], 'next_offset' => 'string'];
```  
