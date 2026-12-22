---
title: "walletStakingInfo"
description: "walletStakingInfo attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: walletStakingInfo  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|halted|[Bool](/API_docs/types/Bool.html) | Optional|
|deposits\_closed|[Bool](/API_docs/types/Bool.html) | Optional|
|apr|[double](/API_docs/types/double.html) | Yes|
|staked|[long](/API_docs/types/long.html) | Yes|
|available|[long](/API_docs/types/long.html) | Yes|
|pending\_ton|[long](/API_docs/types/long.html) | Yes|
|round\_closes\_at|[int](/API_docs/types/int.html) | Yes|
|daily\_profit|[long](/API_docs/types/long.html) | Optional|
|monthly\_profit|[long](/API_docs/types/long.html) | Optional|
|earned\_total|[long](/API_docs/types/long.html) | Optional|



### Type: [wallet.StakingInfo](/API_docs/types/wallet.StakingInfo.html)


### Example:

```
$walletStakingInfo = ['_' => 'walletStakingInfo', 'halted' => Bool, 'deposits_closed' => Bool, 'apr' => double, 'staked' => long, 'available' => long, 'pending_ton' => long, 'round_closes_at' => int, 'daily_profit' => long, 'monthly_profit' => long, 'earned_total' => long];
```  
