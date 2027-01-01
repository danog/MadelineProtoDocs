# feed.setForYouSettings

> feed.setForYouSettings parameters, return type and example

[Back to methods index](index.html)



### Parameters:

| Name     |    Type       | Required |
|----------|---------------|----------|
|translate\_to\_lang|[string](/API_docs/types/string.html) | Optional|
|do\_not\_translate\_langs|Array of [string](/API_docs/types/string.html) | Optional|


### Return type: [FeedSettings](/API_docs/types/FeedSettings.html)

### Can users use this method: **YES**


### Can bots use this method: **YES**


### Can bots use this method over a business connection with the `businessConnectionId` flag: **NO**


### MadelineProto Example ([now async for huge speed and parallelism!](https://docs.madelineproto.xyz/docs/ASYNC.html)):


```php
if (!file_exists('madeline.php')) {
    copy('https://phar.madelineproto.xyz/madeline.php', 'madeline.php');
}
include 'madeline.php';

$MadelineProto = new \danog\MadelineProto\API('session.madeline');
$MadelineProto->start();

$FeedSettings = $MadelineProto->feed->setForYouSettings(translate_to_lang: 'string', do_not_translate_langs: ['string', 'string'], );
```
