# inputBotInlineResultDocument

> Document (media of any type except for photos)

[Back to constructors index](/API_docs/constructors/index.html)



Document (media of any type except for photos)

### Attributes:

| Name     |    Type       | Required | Description |
|----------|---------------|----------|-------------|
|transcribed|[Bool](/API_docs/types/Bool.html) | Optional|
|id|[string](/API_docs/types/string.html) | Yes|Result ID|
|type|[string](/API_docs/types/string.html) | Yes|Result type (see [bot API docs](https://core.telegram.org/bots/api#inlinequeryresult))|
|title|[string](/API_docs/types/string.html) | Optional|Result title|
|description|[string](/API_docs/types/string.html) | Optional|Result description|
|transcription\_timestamps|Array of [TranscriptionTimestamp](/API_docs/types/TranscriptionTimestamp.html) | Optional|
|document|[MessageMedia, Message, Update or InputDocument](/API_docs/types/InputDocument.html) | Optional|Document to send|
|send\_message|[InputBotInlineMessage](/API_docs/types/InputBotInlineMessage.html) | Yes|Message to send when the result is selected|



### Type: [InputBotInlineResult](/API_docs/types/InputBotInlineResult.html)


### Example:

```
$inputBotInlineResultDocument = ['_' => 'inputBotInlineResultDocument', 'transcribed' => Bool, 'id' => 'string', 'type' => 'string', 'title' => 'string', 'description' => 'string', 'transcription_timestamps' => [TranscriptionTimestamp, TranscriptionTimestamp], 'document' => InputDocument, 'send_message' => InputBotInlineMessage];
```
