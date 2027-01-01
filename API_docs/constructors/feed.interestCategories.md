# feed.interestCategories

> feed.interestCategories attributes, type and example

[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|categories|Array of [feed.InterestCategory](/API_docs/constructors/feed.InterestCategory.html) | Yes|
|selected|Array of [int](/API_docs/types/int.html) | Yes|



### Type: [feed.InterestCategories](/API_docs/types/feed.InterestCategories.html)


### Example:

```
$feed_interestCategories = ['_' => 'feed.interestCategories', 'categories' => [feed.InterestCategory, feed.InterestCategory], 'selected' => [int, int]];
```
