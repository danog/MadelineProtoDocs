# account.simBindChallenge

> account.simBindChallenge attributes, type and example

[Back to constructors index](/API_docs/constructors/index.html)



### Attributes:

| Name     |    Type       | Required |
|----------|---------------|----------|
|token|[string](/API_docs/types/string.html) | Yes|
|expires|[int](/API_docs/types/int.html) | Yes|
|numbers|Array of [string](/API_docs/types/string.html) | Yes|



### Type: [account.SimBindChallenge](/API_docs/types/account.SimBindChallenge.html)


### Example:

```
$account_simBindChallenge = ['_' => 'account.simBindChallenge', 'token' => 'string', 'expires' => int, 'numbers' => ['string', 'string']];
```
