---
title: "inputSimBindDiagnosticEvent"
description: "inputSimBindDiagnosticEvent attributes, type and example"
nav_exclude: true
image: https://docs.madelineproto.xyz/favicons/android-chrome-256x256.png
---
# Constructor: inputSimBindDiagnosticEvent  
[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|sim\_present|[Bool](/API_docs/types/Bool.html) | Optional|
|sim\_changed|[Bool](/API_docs/types/Bool.html) | Optional|
|event\_id|[string](/API_docs/types/string.html) | Yes|
|correlation\_id|[string](/API_docs/types/string.html) | Optional|
|trigger|[string](/API_docs/types/string.html) | Yes|
|network|[string](/API_docs/types/string.html) | Yes|
|client\_date|[int](/API_docs/types/int.html) | Yes|
|subscriptions|Array of [InputSimBindDiagnosticSubscription](/API_docs/types/InputSimBindDiagnosticSubscription.html) | Optional|
|active\_subscription\_count|[int](/API_docs/types/int.html) | Optional|
|background\_seconds|[int](/API_docs/types/int.html) | Optional|
|check\_duration\_ms|[int](/API_docs/types/int.html) | Optional|
|reason|[string](/API_docs/types/string.html) | Optional|
|ui\_event|[string](/API_docs/types/string.html) | Optional|
|local\_bound\_subscription\_id|[int](/API_docs/types/int.html) | Optional|
|code\_entry|[string](/API_docs/types/string.html) | Optional|
|retriever\_result|[string](/API_docs/types/string.html) | Optional|
|retriever\_error|[string](/API_docs/types/string.html) | Optional|
|cached\_state\_age\_seconds|[int](/API_docs/types/int.html) | Optional|
|last\_server\_outcome|[string](/API_docs/types/string.html) | Optional|
|sim|[InputSimInfo](/API_docs/types/InputSimInfo.html) | Optional|



### Type: [InputSimBindDiagnosticEvent](/API_docs/types/InputSimBindDiagnosticEvent.html)


### Example:

```
$inputSimBindDiagnosticEvent = ['_' => 'inputSimBindDiagnosticEvent', 'sim_present' => Bool, 'sim_changed' => Bool, 'event_id' => 'string', 'correlation_id' => 'string', 'trigger' => 'string', 'network' => 'string', 'client_date' => int, 'subscriptions' => [InputSimBindDiagnosticSubscription, InputSimBindDiagnosticSubscription], 'active_subscription_count' => int, 'background_seconds' => int, 'check_duration_ms' => int, 'reason' => 'string', 'ui_event' => 'string', 'local_bound_subscription_id' => int, 'code_entry' => 'string', 'retriever_result' => 'string', 'retriever_error' => 'string', 'cached_state_age_seconds' => int, 'last_server_outcome' => 'string', 'sim' => InputSimInfo];
```  
