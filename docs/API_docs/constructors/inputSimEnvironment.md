---
title: "inputSimEnvironment"
description: "inputSimEnvironment attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: inputSimEnvironment  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|wifi|[Bool](/API_docs/types/Bool.html) | Optional|
|cellular|[Bool](/API_docs/types/Bool.html) | Optional|
|vpn|[Bool](/API_docs/types/Bool.html) | Optional|
|roaming|[Bool](/API_docs/types/Bool.html) | Optional|
|airplane|[Bool](/API_docs/types/Bool.html) | Optional|
|network\_mcc\_mnc|[string](/API_docs/types/string.html) | Optional|



### Type: [InputSimEnvironment](/API_docs/types/InputSimEnvironment.html)


### Example:

```
$inputSimEnvironment = ['_' => 'inputSimEnvironment', 'wifi' => Bool, 'cellular' => Bool, 'vpn' => Bool, 'roaming' => Bool, 'airplane' => Bool, 'network_mcc_mnc' => 'string'];
```  
