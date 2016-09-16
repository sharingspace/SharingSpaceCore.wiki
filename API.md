### DEV API KEYS

snipe@snipe.net:
- 568b1bf69a266615e67d00c58ba375f541eb89ed

eric@massmosaic.com:
- 8499e34988abaa6041ff9fd40a7fbb47e1611190

dslinnard@gmail.com:
- 70856dac1a6a2c78a7e05e2dcb92ebebf0aa0420

rayschwartz@vassar.edu
- 6d95d756334fa865c2849ceae388e75cc13274af

### IMPORTANT:

These should be done as GET requests, passing the `X-Authorization` header with the value of the API key you're using. 

For example:

```
curl --header "X-Authorization: 568b1bf69a266615e67d00c58ba375f541eb89ed" https://arcosanti.anyshare-dev.com/api/v1/entries
```


### DEV API URLS

List all entries:
- https://arcosanti.anyshare-dev.com/api/v1/entries
- https://arcosanti.anyshare-dev.com/api/v1/entries?per_page=50
- https://arcosanti.anyshare-dev.com/api/v1/entries?per_page=5&page=2

Show entry ID 20037:
- https://arcosanti.anyshare-dev.com/api/v1/entries/20037

List Members:
- https://arcosanti.anyshare-dev.com/api/v1/members
- https://arcosanti.anyshare-dev.com/api/v1/members?per_page=5
- https://arcosanti.anyshare-dev.com/api/v1/members?per_page=5&page=2

Show member ID 2:
- https://arcosanti.anyshare-dev.com/api/v1/members/2

### TODO:
I'm not sure that I'm actually checking that the user whose API key is being used is actually a member of that community. We'll need to fix that at some point, as it exposes potentially closed group data out to any user with an API key.