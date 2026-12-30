---
title: "account.simBindNonce"
description: "account.simBindNonce attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/account_simBindNonce.html
---
# Constructor: account.simBindNonce  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|nonce|[string](/API_docs/types/string.html) | Yes|
|expires|[int](/API_docs/types/int.html) | Yes|



### Type: [account.SimBindNonce](/API_docs/types/account.SimBindNonce.html)


### Example:

```
$account_simBindNonce = ['_' => 'account.simBindNonce', 'nonce' => 'string', 'expires' => int];
```  
