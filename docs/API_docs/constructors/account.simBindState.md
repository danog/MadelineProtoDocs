---
title: "account.simBindState"
description: "account.simBindState attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/account_simBindState.html
---
# Constructor: account.simBindState  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|bound|[Bool](/API_docs/types/Bool.html) | Optional|
|primary|[Bool](/API_docs/types/Bool.html) | Optional|
|weak|[Bool](/API_docs/types/Bool.html) | Optional|
|required|[Bool](/API_docs/types/Bool.html) | Optional|
|restricted|[Bool](/API_docs/types/Bool.html) | Optional|
|limited|[Bool](/API_docs/types/Bool.html) | Optional|
|until\_date|[int](/API_docs/types/int.html) | Optional|
|prompt|[SimBindPrompt](/API_docs/types/SimBindPrompt.html) | Optional|
|next\_check|[int](/API_docs/types/int.html) | Optional|
|last\_seq|[long](/API_docs/types/long.html) | Optional|



### Type: [account.SimBindState](/API_docs/types/account.SimBindState.html)


### Example:

```
$account_simBindState = ['_' => 'account.simBindState', 'bound' => Bool, 'primary' => Bool, 'weak' => Bool, 'required' => Bool, 'restricted' => Bool, 'limited' => Bool, 'until_date' => int, 'prompt' => SimBindPrompt, 'next_check' => int, 'last_seq' => long];
```  
