---
title: "agent.settings"
description: "agent.settings attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/agent_settings.html
---
# Constructor: agent.settings  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|effort\_supported|[Bool](/API_docs/types/Bool.html) | Optional|
|keys|Array of [agent.ProviderKey](/API_docs/constructors/agent.ProviderKey.html) | Yes|
|active\_provider|[string](/API_docs/types/string.html) | Optional|
|model|[string](/API_docs/types/string.html) | Optional|
|model\_name|[string](/API_docs/types/string.html) | Optional|
|effort|[string](/API_docs/types/string.html) | Optional|



### Type: [agent.Settings](/API_docs/types/agent.Settings.html)


### Example:

```
$agent_settings = ['_' => 'agent.settings', 'effort_supported' => Bool, 'keys' => [agent.ProviderKey, agent.ProviderKey], 'active_provider' => 'string', 'model' => 'string', 'model_name' => 'string', 'effort' => 'string'];
```  
