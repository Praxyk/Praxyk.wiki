### API Main Page

#### Overview
The API defines how any user will interact with our services. All API calls must be accompanied by a validation token, a secret, random, long, expiring series of bits that allows us to uniquely identify a given user.

#### API Docs
##### API Base
[api.praxyk.com/](api.praxyk.com/)

##### Users
[api.praxyk.com/users/](api.praxyk.com/users/)

Logging in requires a username and password

##### Pod Services
[api.praxyk.com/pod/](api.praxyk.com/pod/)

The user will be able to make POD requests by uploading images or sending text in addition to a unique auth token which will verify that the user has the correct permissions to make that request. When the request has been processed and the job has been started, the page will redirect to [api.praxyk.com/results/](api.praxyk.com/results/) where a list of the users jobs will be displayed.

##### Query Results
[api.praxyk.com/results/](api.praxyk.com/results/)

Users with a valid auth token can make `GET` requests to the results page, where a list of jobs will be displayed with the request and result (if the job is finished). If the user has enabled push notifications, in-progress jobs will be updated by the server. Otherwise, the user will need to refresh the page to refresh the data.

A `GET` request to `/results/` will receive the response:

```
{
  "code" : 200,
  "transaction_ids" : ["$transaction_id1", "$transaction_id2", ...],
}
```

##### Example Usage
Through the website:
Users can log in and use the UI to upload images or send text to be processed with all of the details handled for them.

In order to make a direct API call outside of the web UI, a valid auth token will need to be present in the `POST` body and the image/text data will need to be present in the HTTP request header. Any request without a valid auth token will be thrown out. Registered users can retrieve their auth token by making a `GET` call to api.praxyk.com/users/{username}

A successful API request will receive the response:
```
{
  "code" : 200,
  "transaction_id" : "$transaction_id",
}
```

Following this, the server will redirect to `/results/`

When the requested job is finished the server will push a notification to the user who made the request if the user has allowed notifications through their browser or in the `POST` request.
