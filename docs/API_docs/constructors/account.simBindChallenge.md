---
title: "account.simBindChallenge"
description: "account.simBindChallenge attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/account_simBindChallenge.html
---
# Constructor: account.simBindChallenge  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|token|[string](/API_docs/types/string.html) | Yes|
|expires|[int](/API_docs/types/int.html) | Yes|
|numbers|Array of [string](/API_docs/types/string.html) | Yes|



### Type: [account.SimBindChallenge](/API_docs/types/account.SimBindChallenge.html)


### Example:

```
$account_simBindChallenge = ['_' => 'account.simBindChallenge', 'token' => 'string', 'expires' => int, 'numbers' => ['string', 'string']];
```  
