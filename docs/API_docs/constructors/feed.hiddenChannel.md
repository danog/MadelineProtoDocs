---
title: "feed.hiddenChannel"
description: "feed.hiddenChannel attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
redirect_from: /API_docs/constructors/feed_hiddenChannel.html
---
# Constructor: feed.hiddenChannel  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|peer|[long](/API_docs/types/long.html) | Yes|
|hidden\_at|[int](/API_docs/types/int.html) | Yes|



### Type: [feed.HiddenChannel](/API_docs/types/feed.HiddenChannel.html)


### Example:

```
$feed_hiddenChannel = ['_' => 'feed.hiddenChannel', 'peer' => long, 'hidden_at' => int];
```  
