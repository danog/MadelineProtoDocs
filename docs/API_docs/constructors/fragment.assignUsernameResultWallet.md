---
title: "fragment.assignUsernameResultWallet"
description: "fragment.assignUsernameResultWallet attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/fragment_assignUsernameResultWallet.html
---
# Constructor: fragment.assignUsernameResultWallet  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|nft\_address|[string](/API_docs/types/string.html) | Yes|
|payload|[bytes](/API_docs/types/bytes.html) | Yes|
|amount|[long](/API_docs/types/long.html) | Yes|



### Type: [fragment.AssignUsernameResult](/API_docs/types/fragment.AssignUsernameResult.html)


### Example:

```
$fragment_assignUsernameResultWallet = ['_' => 'fragment.assignUsernameResultWallet', 'nft_address' => 'string', 'payload' => 'bytes', 'amount' => long];
```  
