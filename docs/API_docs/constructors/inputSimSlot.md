---
title: "inputSimSlot"
description: "inputSimSlot attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: inputSimSlot  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|embedded|[Bool](/API_docs/types/Bool.html) | Optional|
|number\_readable|[Bool](/API_docs/types/Bool.html) | Optional|
|number\_matches|[Bool](/API_docs/types/Bool.html) | Optional|
|data\_default|[Bool](/API_docs/types/Bool.html) | Optional|
|slot\_index|[int](/API_docs/types/int.html) | Yes|
|sim\_state|[int](/API_docs/types/int.html) | Optional|
|subscription\_id|[int](/API_docs/types/int.html) | Optional|
|home\_mcc\_mnc|[string](/API_docs/types/string.html) | Optional|
|carrier|[string](/API_docs/types/string.html) | Optional|



### Type: [InputSimSlot](/API_docs/types/InputSimSlot.html)


### Example:

```
$inputSimSlot = ['_' => 'inputSimSlot', 'embedded' => Bool, 'number_readable' => Bool, 'number_matches' => Bool, 'data_default' => Bool, 'slot_index' => int, 'sim_state' => int, 'subscription_id' => int, 'home_mcc_mnc' => 'string', 'carrier' => 'string'];
```  
