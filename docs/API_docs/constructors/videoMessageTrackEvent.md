---
title: "videoMessageTrackEvent"
description: "videoMessageTrackEvent attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: videoMessageTrackEvent  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|instant|[Bool](/API_docs/types/Bool.html) | Optional|
|pts|[long](/API_docs/types/long.html) | Yes|
|data|[VideoMessageTrackEventData](/API_docs/types/VideoMessageTrackEventData.html) | Yes|



### Type: [VideoMessageTrackEvent](/API_docs/types/VideoMessageTrackEvent.html)


### Example:

```
$videoMessageTrackEvent = ['_' => 'videoMessageTrackEvent', 'instant' => Bool, 'pts' => long, 'data' => VideoMessageTrackEventData];
```  
