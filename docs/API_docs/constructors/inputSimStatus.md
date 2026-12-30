---
title: "inputSimStatus"
description: "inputSimStatus attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: inputSimStatus  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|fresh|[Bool](/API_docs/types/Bool.html) | Optional|
|ambiguous|[Bool](/API_docs/types/Bool.html) | Optional|
|permission\_prompted|[Bool](/API_docs/types/Bool.html) | Optional|
|status|[SimMatchStatus](/API_docs/types/SimMatchStatus.html) | Yes|
|trigger|[string](/API_docs/types/string.html) | Yes|
|seq|[long](/API_docs/types/long.html) | Yes|
|check\_date|[int](/API_docs/types/int.html) | Yes|
|matched\_subscription\_id|[int](/API_docs/types/int.html) | Optional|
|slots|Array of [InputSimSlot](/API_docs/types/InputSimSlot.html) | Optional|
|active\_subscription\_count|[int](/API_docs/types/int.html) | Optional|
|env|[InputSimEnvironment](/API_docs/types/InputSimEnvironment.html) | Optional|
|ios\_auth\_status|[string](/API_docs/types/string.html) | Optional|
|ios\_hint|[string](/API_docs/types/string.html) | Optional|



### Type: [InputSimStatus](/API_docs/types/InputSimStatus.html)


### Example:

```
$inputSimStatus = ['_' => 'inputSimStatus', 'fresh' => Bool, 'ambiguous' => Bool, 'permission_prompted' => Bool, 'status' => SimMatchStatus, 'trigger' => 'string', 'seq' => long, 'check_date' => int, 'matched_subscription_id' => int, 'slots' => [InputSimSlot, InputSimSlot], 'active_subscription_count' => int, 'env' => InputSimEnvironment, 'ios_auth_status' => 'string', 'ios_hint' => 'string'];
```  
