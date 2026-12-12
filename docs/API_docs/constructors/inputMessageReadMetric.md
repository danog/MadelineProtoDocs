---
title: "inputMessageReadMetric"
description: "inputMessageReadMetric attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: inputMessageReadMetric  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|msg\_id|[int](/API_docs/types/int.html) | Yes|
|view\_id|[long](/API_docs/types/long.html) | Yes|
|time\_in\_view\_ms|[int](/API_docs/types/int.html) | Yes|
|active\_time\_in\_view\_ms|[int](/API_docs/types/int.html) | Yes|
|height\_to\_viewport\_ratio\_permille|[int](/API_docs/types/int.html) | Yes|
|seen\_range\_ratio\_permille|[int](/API_docs/types/int.html) | Yes|
|recommendation\_id|[long](/API_docs/types/long.html) | Optional|
|recommendation\_rank|[int](/API_docs/types/int.html) | Optional|
|recommendation\_role|[string](/API_docs/types/string.html) | Optional|
|surface|[string](/API_docs/types/string.html) | Optional|
|event\_time|[int](/API_docs/types/int.html) | Optional|



### Type: [InputMessageReadMetric](/API_docs/types/InputMessageReadMetric.html)


### Example:

```
$inputMessageReadMetric = ['_' => 'inputMessageReadMetric', 'msg_id' => int, 'view_id' => long, 'time_in_view_ms' => int, 'active_time_in_view_ms' => int, 'height_to_viewport_ratio_permille' => int, 'seen_range_ratio_permille' => int, 'recommendation_id' => long, 'recommendation_rank' => int, 'recommendation_role' => 'string', 'surface' => 'string', 'event_time' => int];
```  
