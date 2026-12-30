---
title: "payments.unlistedStarGifts"
description: "payments.unlistedStarGifts attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/payments_unlistedStarGifts.html
---
# Constructor: payments.unlistedStarGifts  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|count|[int](/API_docs/types/int.html) | Yes|
|gifts|Array of [StarGift](/API_docs/types/StarGift.html) | Yes|
|next\_offset|[string](/API_docs/types/string.html) | Optional|
|chats|Array of [Chat](/API_docs/types/Chat.html) | Yes|
|users|Array of [User](/API_docs/types/User.html) | Yes|



### Type: [payments.UnlistedStarGifts](/API_docs/types/payments.UnlistedStarGifts.html)


### Example:

```
$payments_unlistedStarGifts = ['_' => 'payments.unlistedStarGifts', 'count' => int, 'gifts' => [StarGift, StarGift], 'next_offset' => 'string', 'chats' => [Chat, Chat], 'users' => [User, User]];
```  
