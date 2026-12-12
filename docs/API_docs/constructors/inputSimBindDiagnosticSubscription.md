---
title: "inputSimBindDiagnosticSubscription"
description: "inputSimBindDiagnosticSubscription attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: inputSimBindDiagnosticSubscription  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|subscription\_id|[int](/API_docs/types/int.html) | Yes|
|slot\_index|[int](/API_docs/types/int.html) | Optional|
|sim\_state|[int](/API_docs/types/int.html) | Optional|
|home\_mcc\_mnc|[string](/API_docs/types/string.html) | Optional|



### Type: [InputSimBindDiagnosticSubscription](/API_docs/types/InputSimBindDiagnosticSubscription.html)


### Example:

```
$inputSimBindDiagnosticSubscription = ['_' => 'inputSimBindDiagnosticSubscription', 'subscription_id' => int, 'slot_index' => int, 'sim_state' => int, 'home_mcc_mnc' => 'string'];
```  
