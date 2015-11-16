# Praxyk API Documentation

#### Overview
The API is our contract with all users of Praxyk services that defines exactly how to get data into and results out of our servers. All interactions with our services, even through the [main website](http://www.praxyk.com), happen through requests to this API. 

At a high level, the API needs to allow users to do a few things.
 * Manage their user account. This includes registering an account, updating their information, and being able to query for information on their account. It also involves authenticating requests and managing transaction history.
 * Submit requests to our internal models. This mostly involves giving the users an interface to upload information to our servers to be analyzed.
 * Receive the results of their requests to our internal models.

As of right now, `Praxyk API v.0.1` is live at `api.praxyk.com`. This is not an official release and hence is subject to change, when we reach the official `v.1` release, the `api.praxyk.com/v1/` route will have it's features and structures frozen, guaranteeing a consistent interface to users.

#### Notes About Pagination
Many routes that can return large batches of information to the user are paginated by default. This means that querying these routes will return a limited amount of data, along with a link to the next block of data. For example, calling a paginated-route with no page-related arguments will cause us to return page 0 with a default size of 100 values.

```sh
GET api.praxyk.com/results/12345/
``` 

returns

```json
{
 "code" : 200,
 "page" : {
    "page_number" : 1,
    "results" : ["$item1", "...", "$item100"],
 },
 "next_page" : "api.praxyk.com/results/12345/?page=2",
 "prev_page" : "",
 "first_page" : "api.praxyk.com/results/12345/?page=1",
 "last_page" : "api.praxyk.com/results/12345/?page=6"
}
```

**Note** -  Page numbers start from 1, not 0. 

Every paginated route can take any of the following optional arguments 
 * `pagination` - Boolean, if false we dump all resources to the user in a list. Defaults to true.
 * `page_size` - Page-size tells us how many items to put on each page. The default is 100.
 * `page=X` - This tells us to return a single page, given by X, of size `page_size`.

Every request to a paginated route with `paginated=True` will be returned with a url to access the next page. If there is no next page, this will be the empty string.

Turning off pagination returns a result like this (`N` is the total number of items for `/results/12345`)
```sh
GET api.praxyk.com/results/12345
``` 

returns

```python
{
 "code" : 200,
 "results" : ["$item1", "...", "$itemN"]
}
```



#### API Routes


 **API Base** - `api.praxyk.com`

 **Current Version** - v.0.1

 **Version 1 Release** - Early November, 2015


 * [`/users/`](#users-route)
   * [`GET /users/{user_id}`](#get-a-users-info)
   * [`GET /users/`](#get-all-users-info)
   * [`POST /users/`](#add-a-new-user)
   * [`PUT /users/{user_id}`](#update-an-existing-user)
   * [`DELETE /users/{user_id}`](#delete-a-user)
 * [`/tokens/`](#tokens)
   * [`GET /tokens/`](#confirm-an-access-token)
   * [`POST /tokens/`](#validate-a-user-get-an-access-token)
 * [`/payment/`](#payments)
   * [`GET /payment/`](#get-payment-information)
   * [`POST /payment/`](#add-payment-information)
   * [`DELETE /payment/`](#remove-payment-information)
 * [`/coupon/`](#coupons)
   * [`POST /coupon/`](#add-a-coupon)
 * [`/pod/`](#pod)
   * [`GET /pod/`](#)
   * [`/pod/ocr/`](#pod-ocr)
     * [`GET /pod/ocr/`](#)
     * [`POST /pod/ocr/`](#make-a-new-pod-ocr-request)
   * [`/pod/face_detect/`](#pod-face-detect)
     * [`GET /pod/face_detect/`](#)
     * [`POST /pod/face_detect/`](#make-a-new-face-detect-request)
   * [`/pod/bayes_spam/`](#)
     * [`GET /pod/bayes_spam/`](#)
     * [`POST /pod/bayes_spam/`](#)
 * [`/tlp/`](#)
 * [`/transactions/`](#transactions)
   * [`GET /transactions/`](#get-all-user-transactions)
   * [`GET /transactions/{transaction_id}`](#get-a-single-transaction)
   * [`PUT /transactions/{transaction_id}`](#update-a-transaction)
 * [`/results/`](#results)
   * [`GET /results/{transaction_id}`](#get-results-for-a-single-transaction) 

There is one more section that is not itself a route, but it describes the specific results returned for the different POD models that are available. This is the [Predictions](#predictions) section at the bottom of this page.

___
___


### Users Route
The users route (`/users/`) is used for all things related to individual users. This includes creating a user (POST), partially/fully updating a user (PUT), and getting limited info about a user (GET).

___

#### Add a New User
Add a new user to the system. Any user can post a registration request, but they must confirm their email before they are allowed to login. Email confirmations are sent from our servers upon completion of this request. Note that emails must be unique in our system.

`POST /users/`

**Parameters**

 Name       | Type       | Description                            | Optional
----------- | ---------- | -------------------------------------- | ------------------
   email    | _string_   | The email associated with the user     | No
   name     | _string_   | The full name of the user (one string).| No
   password | _string_   | Password for the new user              | No
 
**RESPONSE**
```json
{
  "code" : 200,
  "user" : {
    "email": "$new_email",
    "user_id" : "$user_id",
    "name" : "$user_name",
    "active" : "$account_confirmed",
    "uri" : "api.praxyk.com/users/$user_id",
    "transactions_url" : "api.praxyk.com/transactions/?user_id=$user_id",
    "created_at" : "$creation_time"
  } 
}
 ```
___
#### Update an Existing User
To update an existing user, perform the action below. This action must be authenticated by a token from the user being updated.

`PUT /users/{userid}`

**Parameters**

 Name       | Type       | Description                         | Optional
----------- | ---------- | ----------------------------------- | ------------------
   token    | _string_   | User's temporary access token.       | No
   email    | _string_   | The email associated with the user  | Yes
   password | _string_   | Updated password for the user       | Yes
 
**RESPONSE**
```json
{
  "code" : 200,
  "user" : {
    "email": "$new_email",
    "user_id" : "$user_id",
    "name" : "$user_name",
    "active" : "$account_confirmed",
    "uri" : "api.praxyk.com/users/$user_id",
    "transactions_url" : "api.praxyk.com/transactions/?user_id=$user_id",
    "created_at" : "$creation_time"
  } 
 }
 ```
___

#### Get a User's Info
This returns information on a user, their transactions, and results. Note that the transactions are returned as a URL through which the caller can get paginated transaction information.

`GET /users/{userid}`

**Parameters**

 Name       | Type       | Description                      | Optional
----------- | ---------- | -------------------------------- | ------------------
   token    | _string_   | User's temporary access token.    | No

**RESPONSE**
```json
{
  "code" : 200,
  "user" : {
    "email": "$new_email",
    "user_id" : "$user_id",
    "name" : "$user_name",
    "active" : "$account_confirmed",
    "uri" : "api.praxyk.com/users/$user_id",
    "transactions_url" : "api.praxyk.com/transactions/?user_id=$user_id",
    "created_at" : "$creation_time"
  }
 }
 ```

___

#### Get All User's Info
This is a route restricted to administrators, if you have an admin key you can query this route to get a paginated list of users sorted on their creation time in either ascending or descending order.

`GET /users/`

**Parameters**

 Name        | Type       | Description                      | Optional
------------ | ---------- | -------------------------------- | ------------------
   token     | _string_   | User's temporary access token.    | No
reverse_sort | _bool_     | Tells us to return accounts, oldest to newest. | Yes (default=True)
 pagination  | _bool_     | If false, all results are dumped to the user.  | Yes (defaults to true)
   page      | _int_      | The 'page' of transactions you want returned.  | Yes (defaults to 1)
page_size    | _int_      | The number of results on each page returned.   | Yes (defaults to 100)

**RESPONSE**
```json
{
  "code" : 200,
  "next_page" : "api.praxyk.com/users/?page=$page+1",
  "first_page" : "api.praxyk.com/users/?page=1",
  "last_page" : "api.praxyk.com/users/?page=${total/page_size + 1}",
  "page" : {
      "page_number" : "$page",
      "users" : [
        {
           "email": "$new_email",
           "user_id" : "$user_id",
           "name" : "$user_name",
           "active" : "$account_confirmed",
           "uri" : "api.praxyk.com/users/$user_id",
           "transactions_url" : "api.praxyk.com/transactions/?user_id=$user_id",
           "created_at" : "$creation_time"
         },
         {"..." : "..."},
         {"..." : "..."}
     ]
   }
 }
 ```

___

#### Delete A User
This call will remove the given user's account from our system, including all stored result-data. Transaction history will be kept until last bill is paid.

`DELETE /users/{userid}`

**Parameters**

 Name       | Type       | Description                         | Optional
----------- | ---------- | ----------------------------------- | ------------------
   token    | _string_   | User's temporary access token.       | No

**RESPONSE**
```json
{
  "code" : 200,
  "user" : {
    "email": "$new_email",
    "user_id" : "$user_id",
    "name" : "$user_name",
    "active" : "$account_confirmed",
    "uri" : "api.praxyk.com/users/$user_id",
    "transactions_url" : "api.praxyk.com/transactions/?user_id=$user_id",
    "created_at" : "$creation_time"
  } 
}
 ```
___
___


### Tokens
Tokens are used to perform requests, but they are temporary and thus the user must be revalidated every once in a while.

___

#### Validate a User, get an Access Token
This is used to get a temp access token that authorizes and validates the given user.

`POST /tokens/`

**Parameters**

 Name       | Type       | Description                              | Optional
----------- | ---------- | ---------------------------------------- | ------------------
 email      | _string_   | the email of the user being validated.   | No
 password   | _string_   | The user's password.                     | No

 
**RESPONSE**
```json
{
  "code" : 200,
  "user" : {
    "email": "$new_email",
    "user_id" : "$user_id",
    "name" : "$user_name",
    "active" : "$account_confirmed",
    "uri" : "api.praxyk.com/users/$user_id",
    "transactions_url" : "api.praxyk.com/transactions/?user_id=$user_id",
    "created_at" : "$creation_time"
  }, 
  "token" : "$token_str",
 }
 ```

___

#### Confirm an Access Token
This route can be used to confirm that an access token is valid, and will return the same information that is returned upon logging in with an email and password.

`GET /tokens/`

**Parameters**

 Name       | Type       | Description                              | Optional
----------- | ---------- | ---------------------------------------- | ------------------
token       | _string_   | User's temporary access token.           | No

 
**RESPONSE**
```json
{
  "code" : 200,
  "user" : {
    "email": "$new_email",
    "user_id" : "$user_id",
    "name" : "$user_name",
    "active" : "$account_confirmed",
    "uri" : "api.praxyk.com/users/$user_id",
    "transactions_url" : "api.praxyk.com/transactions/?user_id=$user_id",
    "created_at" : "$creation_time"
  }, 
  "token" : "$token_str",
 }
 ```

___
___

### Payments
`api.praxyk.com/payment/` is the handler for payment method information. This includes setting, removing, and viewing.

___

#### Get Payment Information
This route returns the payment information of a user. To implement the call, the user must be authenticated with an auth token and only their payment info is returned.

`GET /payment/{user_id}`

**Parameters**

 Name       | Type       | Description                                   | Optional
----------- | ---------- | --------------------------------------------- | ------------------
   token    | _string_   | User's temporary access token.                | No
   user_id  | _string_   | ID of the user whose data you're requesting.  | No

**RESPONSE**

```javascript
{
  "code":200,
  "message":"",
  "number":last4,
  "exp_month":exp_month,
  "exp_year":exp_year,
  "name":"name",
  "address1":"address_line1",
  "address2":"address_line2",
  "city":"address_city",
  "state":"address_state",
  "zip":address_zip,
  "brand":"brand"
}
```

___

#### Add Payment Information
This route adds the payment information to a user. To implement the call, the user must be authenticated with an auth token and their payment info is added to only their account. The credit/debit card information must pass cvc and billing address checks inorder to be valid.

`POST /payment/{user_id}`


**Parameters**

 Name           | Type       | Description                                   | Optional
--------------- | ---------- | --------------------------------------------- | ------------------
   token        | _string_   | User's temporary access token.                | No
   user_id      | _string_   | ID of the user whose data you're requesting.  | No
   name         | _string_   | Name of the Card Holder.                      | No
   card_number  | _int_      | Number of the credit/debit card.              | No
   exp_month    | _int_      | Month of the expiration date.                 | No
   exp_year     | _int_      | Year of the expiration date.                  | No
   cvc          | _int_      | The security code on the back of the card.    | No
   address1     | _string_   | The first line of the billing address.        | No
   address2     | _string_   | The second line of the billing address.       | Yes
   city         | _string_   | The city of the billing address.              | No
   state        | _string_   | The state of the billing address.             | No
   zip          | _int_      | The zip code of the billing address.          | No
   
**RESPONSE**

```json
{
  "code":200,
  "message":"The Card was added!"
}
```
___

#### Remove Payment Information
This will remove your payment information as well as deactivate your account which won't let you make any more requests via the api. 

`DELETE /payment/{user_id}`

**Parameters**

 Name           | Type       | Description                                   | Optional
--------------- | ---------- | --------------------------------------------- | ------------------
   token        | _string_   | User's temporary access token.                | No
   user_id      | _string_   | ID of the user whose data you're requesting.  | No

**RESPONSE**

```json
{
  "code":200,
  "message":"The Card was removed"
```
___
___

### Coupons
`api.praxyk.com/coupon/` is the portal to add coupons to your account. There may only be one coupon active at a time and it must be valid.

___

#### Add a Coupon 
This is the only route available and will replace the coupon if there is already one active.

`POST /coupon/{user_id}`

**Parameters**

 Name           | Type       | Description                                   | Optional
--------------- | ---------- | --------------------------------------------- | ------------------
   token        | _string_   | User's temporary access token.                | No
   user_id      | _string_   | ID of the user whose data you're requesting.  | No
   coupon       | _string_   | Coupon Code                                   | No

**RESPONSE**

```json
{
  "code":200,
  "message":"The Coupon was added!"
}
```

___
___
### Transactions
`api.praxyk.com/transactions/` is the portal for all specific transaction information. Transactions are records that are generated for every service request that a user makes through our API. For instance, if a user makes a request to `api.praxyk.com/pod/bayes_spam/` with 100 email-bodies as data, a single transaction record is generated to group together those 100 inputs and their corresponding outputs.
The user is given the ID of this transaction as a return to making the call to the `/pod/` service, and they can use this ID to obtain information on the status of their request by using the routes described in this section. Transactions can also be named upon creation, which makes it easier to recall what purpose each transaction served.


___

#### Get All User Transactions
This route can be used to access a user's entire history of transactions. Users must be authorized with an auth token to perform this request, and they can only access their own transaction history. The `user_id` field is required and for regular users must match the user who owns the token that is given with the request, administrators can request the transaction history of any or all users. Transactions follow the paginated result template defined at the top of this spec.

Some notes about return values - `command_url` is the url that the transaction was generated from. For instance, if a user makes a request to the OCR model of the POD service of API v1, the `command_url` would be `/v1/pod/ocr/`. For the same request, the `service` value would be `pod`, and the `model` value would be `ocr`. 


`GET /transactions/`

**Parameters**

 Name       | Type       | Description                                   | Optional
----------- | ---------- | --------------------------------------------- | ------------------
   token    | _string_   | User's temporary access token.                | No
   user_id  | _string_   | ID of the user whose data you're requesting.  | Yes (required for regular-users)
 pagination | _bool_     | If false, all results are dumped to the user. | Yes (defaults to true)
   page     | _int_      | The 'page' of transactions you want returned. | Yes (defaults to 1)
page_size   | _int_      | The number of results on each page returned.  | Yes (defaults to 100)

 
**RESPONSE**

If `pagination=True` (default action)
```json
{
  "code" : 200,
  "user_id" : "$user_id",
  "next_page" : "http://api.praxyk.com/v1/transactions/?user_id=$user_id&page=$page_number+1",
  "first_page" : "http://api.praxyk.com/v1/transactions/?user_id=$user_id&page=1",
  "last_page" : "http://api.praxyk.com/v1/transactions/?user_id=$user_id&page=${total/page_size + 1}",
  "page" : {
    "page_number" : "$page_number",
    "transactions" : [
      {
        "trans_id" : "$trans_id1",
        "name"  : "$trans_name1",
        "user_id" : "$user_id1",
        "command_url" : "$command_url1",
        "data_url" : "$data_url1",
        "results_url" : "api.praxyk.com/results/$trans_id1",
        "user_url"  : "api.praxyk.com/users/$user_id1",
        "status"   : "$status1",
        "service"  : "$praxyk_service1",
        "model" : "$praxyk_model1",
        "created_at" : "$created_at1",
        "finished_at" : "$finished_at1",
        "uploads_total" : "$num_files_uploaded1",
        "uploads_success" : "$num_uploads_success1",
        "uploads_failed" : "$num_uploads_failed1",
        "size_total_KB" : "$total_files_size_KB1",
        "uri" : "http://api.praxyk.com/transactions/$trans_id1",
      },
      {"..." : "..."},
      {"..." : "..."}
    ] 
  }
}
 ```

**RESPONSE**

If `pagination=False`
```json
{
  "code" : 200,
  "user_id" : "$user_id",
  "transactions" : [
    {
      "trans_id" : "$trans_id1",
      "name" : "$trans_name1",
      "user_id" : "$user_id1",
      "command_url" : "$command_url1",
      "data_url" : "$data_url1",
      "results_url" : "api.praxyk.com/results/$trans_id1",
      "user_url"  : "api.praxyk.com/users/$user_id1",
      "status"   : "$status1",
      "service"  : "$praxyk_service1",
      "model" : "$praxyk_model1",
      "created_at" : "$created_at1",
      "finished_at" : "$finished_at1",
      "uploads_total" : "$num_files_uploaded1",
      "uploads_success" : "$num_uploads_success1",
      "uploads_failed" : "$num_uploads_failed1",
      "size_total_KB" : "$total_files_size_KB1",
      "uri" : "api.praxyk.com/transactions/$trans_id1",
    },
    {"..." : "..."},
    {"..." : "..."}
  ] 
}
 ```

___

#### Get a Single Transaction
After making a request to a Praxyk service, the user is returned a transaction ID. They can use that ID to call a route under this category, which will return the specifics of that instance. The transaction object returned includes information on the number of files in the request and the total size of those files, which will count towards user data-ingress charges.


`GET /transactions/{transaction_id}`

**Parameters**

 Name       | Type       | Description                                   | Optional
----------- | ---------- | --------------------------------------------- | ------------------
   token    | _string_   | User's temporary access token.                 | No

 
**RESPONSE**
```json
{
  "code" : 200,
  "transaction" :
    {
      "trans_id" : "$trans_id",
      "name" : "$trans_name",
      "user_id" : "$user_id",
      "command_url" : "$command_url",
      "data_url" : "$data_url",
      "results_url" : "api.praxyk.com/results/$trans_id",
      "user_url"  : "api.praxyk.com/users/$user_id",
      "status"   : "$status",
      "service"  : "$praxyk_service1",
      "model" : "$praxyk_model1",
      "created_at" : "$created_at",
      "finished_at" : "$finished_at",
      "uploads_total" : "$num_files_uploaded",
      "uploads_success" : "$num_uploads_success",
      "uploads_failed" : "$num_uploads_failed",
      "size_total_KB" : "$total_files_size_KB",
      "uri" : "api.praxyk.com/transactions/$trans_id",
    }
}
 ```

___

#### Update a Transaction
There are times when a user might want to change an active transaction, to cancel one in progress for instance. To do such they can use the route described below.


`PUT /transactions/{transaction_id}`

**Parameters**

 Name       | Type       | Description                                   | Optional
----------- | ---------- | --------------------------------------------- | ------------------
   token    | _string_   | User's temporary access token.                 | No
   cancel   | _bool_     | Flag, if true any in-progress processing will stop.   | Yes

 
**RESPONSE**
```json
{
  "code" : 200,
  "transaction" :
    {
      "trans_id" : "$trans_id",
      "name" : "$trans_name",
      "command_url" : "$command_url",
      "data_url" : "$data_url",
      "results_url" : "api.praxyk.com/results/$trans_id",
      "status"   : "$status",
      "service"  : "$praxyk_service1",
      "model" : "$praxyk_model1",
      "created_at" : "$created_at",
      "uploads_total" : "$num_files_uploaded",
      "uploads_success" : "$num_uploads_success",
      "uploads_failed" : "$num_uploads_failed",
      "size_total_KB" : "$total_files_size_MB"
    }
}
 ```


___
___

### POD
`api.praxyk.com/pod/` is the high-level route for all Prediction on Demand services. This route is used to pass data that needs analysis to specific POD models, the actual predictions made on the data that is passed in available through the `/results/{transaction_id}` route, where `transaction_id` is an ID that uniquely identifies your request through the Praxyk API. 

As of right now, no actual requests are made through `/pod/`, only through it's sub-routes which are shown below.


___
___

### POD-OCR
Optical character recognition (OCR) is one of the first services to be offered through the Praxyk API, and it allows users to extract strings of text that present in a submitted image file. 


___


#### Make a New POD-OCR Request

This route is used to instantiate a new request to the POD Optical Character Recognition service. It takes an authorization token from the user and a list of image-files. The images can be any one of png, tif, tiff, jpg, bmp. You will receive in return a group of meta-data describing the transaction, including a transaction ID that you can use to track the progress of and access the results of your request.

`POST /pod/ocr/`

**Parameters**

 Name       | Type       | Description                                   | Optional
----------- | ---------- | --------------------------------------------- | ------------------
   token    | _string_   | User's temporary access token.                 | No
   files    | _list_     | List of valid image file to perform recognition on. | No
   name     | _string_   | Name to store the Transaction under.   | Yes (defaults to "user_{$user_id}_trans_{$trans_id}")
 
**RESPONSE**
```json
{
  "code" : 200,
  "transaction" :
    {
      "trans_id" : "$trans_id",
      "name" : "$trans_name",
      "user_id" : "$user_id",
      "command_url" : "$command_url",
      "data_url" : "$data_url",
      "results_url" : "api.praxyk.com/results/$trans_id",
      "user_url"  : "api.praxyk.com/users/$user_id",
      "status"   : "$status",
      "service"  : "pod",
      "model" : "ocr",
      "created_at" : "$created_at",
      "finished_at" : "$finished_at",
      "uploads_total" : "$num_files_uploaded",
      "uploads_success" : "$num_uploads_success",
      "uploads_failed" : "$num_uploads_failed",
      "size_total_KB" : "$total_files_size_KB",
      "uri" : "api.praxyk.com/transactions/$trans_id",
    }
}
 ```

___

### POD-Face-Detect
This route exposes our pre-trained facial-detection models for your use. These models take in from one to however many images, and for each one will try and find as many faces as possible. This is described in more details below.


___

#### Make a New POD-Face-Detect Request

This route is used to instantiate a new request to the POD Facial Detection service. It takes an authorization token from the user and a list of image-files. The images can be any one of png, jpg, bmp. You will receive in return a group of meta-data describing the transaction, including a transaction ID that you can use to track the progress of and access the results of your request.

`POST /pod/face_detect/`

**Parameters**

 Name       | Type       | Description                                   | Optional
----------- | ---------- | --------------------------------------------- | ------------------
   token    | _string_   | User's temporary access token.                 | No
   files    | _list_     | List of valid image files to perform recognition on. | No
   name     | _string_   | Name to store the Transaction under.   | Yes (defaults to "user_{$user_id}_trans_{$trans_id}")


 
**RESPONSE**
```json
{
  "code" : 200,
  "transaction" :
    {
      "trans_id" : "$trans_id",
      "name" : "$trans_name",
      "user_id" : "$user_id",
      "command_url" : "$command_url",
      "data_url" : "$data_url",
      "results_url" : "api.praxyk.com/results/$trans_id",
      "user_url"  : "api.praxyk.com/users/$user_id",
      "status"   : "$status",
      "service"  : "pod",
      "model" : "face_detect",
      "created_at" : "$created_at",
      "finished_at" : "$finished_at",
      "uploads_total" : "$num_files_uploaded",
      "uploads_success" : "$num_uploads_success",
      "uploads_failed" : "$num_uploads_failed",
      "size_total_KB" : "$total_files_size_KB",
      "uri" : "api.praxyk.com/transactions/$trans_id",
    }
}
 ```

___
___

### Results
The transactions route just defines meta-data about a request made to a specific Praxyk service and model. In order to receive the fruits of your request to Praxyk services, you must query the `/results/` route of our API. This route allows you to get the results for each item that you uploaded for analysis via any of services and models.

___

#### Get Results for a Single Transaction
After making a request to a Praxyk service, you will have received a transaction ID. If you don't have this transaction ID, you can recover it by querying the `/transactions/?user_id=X` route. See the transactions sections of this document for more information.

You can recover the results of your requests by querying this route with a specific transaction ID. This will return a paginated structure of results, where each result includes it's upload identifier (file-name for instance), the output from the machine learning model for input, and other meta-data.

Since each model returns a different format of prediction, the predictions returned from each model are in their own dictionary under `result['prediction']`. Based on the model and service types of the transaction (OCR, spam-recognition, etc.), you can figure out how to get the relevant data out of the prediction dictionary. The data returned in the prediction dictionary for each specific service is in the next section of this spec.


`GET /results/{transaction_id}`

**Parameters**

 Name       | Type       | Description                                   | Optional
----------- | ---------- | --------------------------------------------- | ------------------
   token    | _string_   | User's temporary access token.                 | No
 pagination | _bool_     | If false, all results are dumped to the user. | Yes (defaults to true)
   page     | _int_      | The 'page' of transactions you want returned. | Yes (defaults to 1)
page_size   | _int_      | The number of results on each page returned.  | Yes (defaults to 100)

**RESPONSE**

If `pagination=True` (default action)
```json
{
  "code" : 200,
  "next_page" : "http://api.praxyk.com/v1/results/{transaction_id}?page=$page_number+1",
  "first_page" : "http://api.praxyk.com/v1/results/transaction_id}?page=1",
  "last_page" : "http://api.praxyk.com/v1/results/transaction_id}?page=${total/page_size + 1}",
  "page" : {
    "page_number" : "$page_number",
    "results" : [
      {
        "created_at": "2015-10-22 19:53:08", 
        "finished_at": "2015-10-22 19:53:14", 
        "item_name": "$image_name", 
        "item_number": "$item_number", 
        "prediction": {
            "prediction_key1" : "prediction_val1", 
            "prediction_key2" : "prediction_val2", 
            "..."  : "..."
        },
        "size_KB": "$result_size", 
        "status": "$result_status", 
        "uri": "http://api.praxyk.com/v1/results/{transaction_id}?page_size=1&page={$item_number}"
      }, 
      {"..." : "..."},
      {"..." : "..."}
    ] 
  },
  "transaction" :
    {
      "trans_id" : "$trans_id",
      "name" : "$trans_name",
      "user_id" : "$user_id",
      "command_url" : "$command_url",
      "data_url" : "$data_url",
      "results_url" : "api.praxyk.com/results/$trans_id",
      "user_url"  : "api.praxyk.com/users/$user_id",
      "status"   : "$status",
      "service"  : "$praxyk_service1",
      "model" : "$praxyk_model1",
      "created_at" : "$created_at",
      "finished_at" : "$finished_at",
      "uploads_total" : "$num_files_uploaded",
      "uploads_success" : "$num_uploads_success",
      "uploads_failed" : "$num_uploads_failed",
      "size_total_KB" : "$total_files_size_KB",
      "uri" : "api.praxyk.com/transactions/$trans_id",
    }
}
 ```

**RESPONSE**

If `pagination=False`
```json
{
  "code" : 200,
  "results" : [
      {
        "created_at": "2015-10-22 19:53:08", 
        "finished_at": "2015-10-22 19:53:14", 
        "item_name": "$image_name", 
        "item_number": "$item_number", 
        "prediction": {
            "prediction_key1" : "prediction_val1", 
            "prediction_key2" : "prediction_val2", 
            "..."  : "..."
        },
        "size_KB": "$result_size", 
        "status": "$result_status", 
        "uri": "http://api.praxyk.com/v1/results/{transaction_id}?page_size=1&page={$item_number}"
      }, 
      {"..." : "..."},
      {"..." : "..."}
    ] 
  },
  "transaction" :
    {
      "trans_id" : "$trans_id",
      "name" : "$trans_name",
      "user_id" : "$user_id",
      "command_url" : "$command_url",
      "data_url" : "$data_url",
      "results_url" : "api.praxyk.com/results/$trans_id",
      "user_url"  : "api.praxyk.com/users/$user_id",
      "status"   : "$status",
      "service"  : "$praxyk_service1",
      "model" : "$praxyk_model1",
      "created_at" : "$created_at",
      "finished_at" : "$finished_at",
      "uploads_total" : "$num_files_uploaded",
      "uploads_success" : "$num_uploads_success",
      "uploads_failed" : "$num_uploads_failed",
      "size_total_KB" : "$total_files_size_KB",
      "uri" : "api.praxyk.com/transactions/$trans_id",
    }
}
 ```

___
___

### Predictions
When you query for your results, you get returned a bunch of dictionaries filled with meta-data and a single sub-dictionary called `prediction` (see what's returned from `/results/XX` route above for more info). What that prediction dictionary contains depends on what service and model that result corresponds to. If you don't know what services and models are in terms of the Praxyk API, see the top of this spec.

___

#### Predictions for POD-OCR
Each request to the Optical Character Recognition model of the POD service entails providing the API with a series of images, and you expect a string of characters comprising the OCR-models prediction to be returned for each image submitted. This is exactly what the prediction dictionary for the POD-OCR service returns.

Below is a single request dictionary that corresponds to a POD-OCR transaction, notice that the prediction dictionary contains only one item - `result_string`. This is a single string that is the output of our OCR model on the image given by `item_name`.

```json
{
   "created_at": "2015-10-22 19:53:08", 
   "finished_at": "2015-10-22 19:53:14", 
   "item_name": "$image_name", 
   "item_number": "$item_number", 
   "prediction": {
       "result_string" : "$ocr_prediction_string"
   },
   "size_KB": "$result_size", 
   "status": "$result_status", 
   "uri": "http://api.praxyk.com/v1/results/{transaction_id}?page_size=1&page={$item_number}"
}
```

___

#### Predictions for POD-Face-Detect
The predictions returned for this service are a bit more complicated than for the OCR service. For each image, you are returned a list of dictionaries, where each dictionary describes a single face found in the image. Each face is described by many different features, like the tip of the nose, the corners of the mouth, the ears, etc. We also return a bounding box, which specified the upper-left corner of the head and the dimensions of the box.

All of the points returned are in integer pairs of pixel values. For example

```json
{"nose_root" : [254, 312]}
```

means that the root of the nose is located at the intersection of the 254th pixel going right in the x-direction, and the 312th pixel going down in the y-direction.

Below is the full json struct returned from a request to the `/results/:trans_id` route for a transaction that makes a facial-recognition request. Note that the list of faces found in a single image is not paginated, if we find a thousand faces in a single image we will return a json string describing those thousand faces. 

```json
{
   "created_at": "2015-10-22 19:53:08", 
   "finished_at": "2015-10-22 19:53:14", 
   "item_name": "$image_name", 
   "item_number": "$item_number", 
   "prediction": {
       "faces" : [
         {
           "canthi_rr": [49, 111],
           "brow_lr": [71, 107],"brow_rr": [46, 107],
           "nose_r": [61, 126], "nose_l": [71, 126],
           "brow_lc": [79, 105], "canthi_rl": [59, 113],
           "mouth_corner_r": [59, 137], "chin": [67, 147],
           "head": [37, 89], "brow_rc": [52, 107],
           "canthi_ll": [82, 110], "ear_r": [43, 125],
           "brow_rl": [58, 107], "canthi_lr": [73, 111],
           "nose_root": [65, 111], "dimensions": [60, 60],
           "mouth_lower": [67, 140], "nose_tip": [67, 128],
           "ear_l": [88, 125], "mouth_corner_l": [76, 135],
           "mouth_upper": [67, 135]
         },
         { "..." : "..." },
         { "..." : "..." },
      ]
   },
   "size_KB": "$result_size", 
   "status": "$result_status", 
   "uri": "http://api.praxyk.com/v1/results/{transaction_id}?page_size=1&page={$item_number}"
}
```