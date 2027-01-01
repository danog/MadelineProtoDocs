# payments.unlistedStarGifts

> payments.unlistedStarGifts attributes, type and example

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
