### API KEYS

snipe@snipe.net:
- Dev: 568b1bf69a266615e67d00c58ba375f541eb89ed
- Prod: 5a838be85fd3877bca6571a0c92536fea45971c0

eric@massmosaic.com:
- Dev: 8499e34988abaa6041ff9fd40a7fbb47e1611190
- Prod: 5bb7de548785c6863602b1947d594385ed6d4a88

dslinnard@gmail.com:
- Dev: 70856dac1a6a2c78a7e05e2dcb92ebebf0aa0420
- Prod: 97481524855df654062b26bfcb5a12bd4212f524

rayschwartz@vassar.edu
- Dev: 6d95d756334fa865c2849ceae388e75cc13274af
- Prod: 

rob@anysha.re
- Dev:
- Prod: ca5e0d440819c15ac47551e5d2daf7d823454d55

### IMPORTANT:

These should be done as GET requests, passing the `X-Authorization` header with the value of the API key you're using. 

For example:

Dev:

```
curl --header "X-Authorization: 568b1bf69a266615e67d00c58ba375f541eb89ed" https://arcosanti.anyshare-dev.com/api/v1/entries
```

Prod:

```
curl --header "X-Authorization: 5a838be85fd3877bca6571a0c92536fea45971c0" https://arcosanti.anysha.re/api/v1/entries
```

### API URLS

Dev: List all entries:
- https://arcosanti.anyshare-dev.com/api/v1/entries
- https://arcosanti.anyshare-dev.com/api/v1/entries?per_page=50
- https://arcosanti.anyshare-dev.com/api/v1/entries?per_page=5&page=2

Prod: List all entries:
- https://arcosanti.anysha.re/api/v1/entries
- https://arcosanti.anysha.re/api/v1/entries?per_page=50
- https://arcosanti.anysha.re/api/v1/entries?per_page=5&page=2

Dev: Show entry ID 20037:
- https://arcosanti.anyshare-dev.com/api/v1/entries/20037

Prod: Show entry ID 20164:
- https://arcosanti.anysha.re/api/v1/entries/20164


Dev: List Members:
- https://arcosanti.anyshare-dev.com/api/v1/members
- https://arcosanti.anyshare-dev.com/api/v1/members?per_page=5
- https://arcosanti.anyshare-dev.com/api/v1/members?per_page=5&page=2

Prod: List Members:
- https://arcosanti.anysha.re/api/v1/members
- https://arcosanti.anysha.re/api/v1/members?per_page=5
- https://arcosanti.anysha.re/api/v1/members?per_page=5&page=2

Dev: Show member ID 2:
- https://arcosanti.anyshare-dev.com/api/v1/members/2

Prod: Show member ID 20003:
- https://arcosanti.anyshare-dev.com/api/v1/members/20003

### TODO:
I'm not sure that I'm actually checking that the user whose API key is being used is actually a member of that community. We'll need to fix that at some point, as it exposes potentially closed group data out to any user with an API key.