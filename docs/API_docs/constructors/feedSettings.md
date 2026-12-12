---
title: "feedSettings"
description: "feedSettings attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: feedSettings  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|exclude\_archive|[Bool](/API_docs/types/Bool.html) | Optional|
|open\_added|[Bool](/API_docs/types/Bool.html) | Optional|
|expanded\_view|[Bool](/API_docs/types/Bool.html) | Optional|
|filter\_ids|Array of [int](/API_docs/types/int.html) | Yes|
|for\_you\_translate\_to\_lang|[string](/API_docs/types/string.html) | Optional|
|for\_you\_do\_not\_translate\_langs|Array of [string](/API_docs/types/string.html) | Optional|



### Type: [FeedSettings](/API_docs/types/FeedSettings.html)


### Example:

```
$feedSettings = ['_' => 'feedSettings', 'exclude_archive' => Bool, 'open_added' => Bool, 'expanded_view' => Bool, 'filter_ids' => [int, int], 'for_you_translate_to_lang' => 'string', 'for_you_do_not_translate_langs' => ['string', 'string']];
```  
