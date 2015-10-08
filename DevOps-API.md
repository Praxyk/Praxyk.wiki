DevOps API Documentation
===============

This document defines the API for the Praxyk devops server, which controls the compute resource distribution for our development group. 

**Host** - `devops.praxyk.com`

**High Level Routes**

This is a list of all the highest level routes for the API.

 * `/users/` - User creation, deletion, management.
 * `/compute/` - VM creation, deletion, management.
 * `/snapshots/` - VM-snapshot creation, deletion, management.
 * `/sshkeys/` - User SSH-key management.
 * `/tokens/` - Used to grab session-access tokens for a user.

___
___


### Users Route
The users route (`/users/`) is used for all things related to individual users. This includes creating a user (POST), partially/fully updating a user (PATCH), and getting limited info about a user (GET).

___

#### Add a New User
Add a new user to the system. Username must be unique. Only users with root priviledges can add users to the system.

`POST /users/`

**Parameters**

 Name       | Type       | Description                         | Optional
----------- | ---------- | ----------------------------------- | ------------------
   name     | _string_   | The username of the new user        | No
   token    | _string_   | Users temporary access token.       | No
   email    | _string_   | The email associated with the user  | No
   pwd      | _string_   | Password for the new user           | No
   auth     | _int_      | The auth level for the new user.    | No
   token    | _string_   | 512-bit auth token for root user.   | No
 
**RESPONSE**
```json
{
  "code" : 200,
  "token": "$new_access_token"
 }
 ```
___
#### Update an Existing User
To update an existing user, perform the action below. This action must be authenticated by a token either from the given user or from the root user.

`PATCH /users/{user}`

**Parameters**

 Name       | Type       | Description                         | Optional
----------- | ---------- | ----------------------------------- | ------------------
   token    | _string_   | Users temporary access token.       | No
   email    | _string_   | The email associated with the user  | Yes
   pwd      | _string_   | Updated password for the user       | Yes
 
**RESPONSE**
```json
{
 "code" : 200,
 "name" : "$username",
 "email": "$user_email"
 }
 ```
___

#### Get a User's Info
This returns the users info given a name and a auth token for that user or root.

`GET /users/{user}`

**Parameters**

 Name       | Type       | Description                      | Optional
----------- | ---------- | -------------------------------- | ------------------
   token    | _string_   | Users temporary access token.    | No

**RESPONSE**
```json
{
  "code" : 200,
  "name" : "$username",
  "email": "$user_email",
  "instances" : ["$inst_id", "$inst_id_2", "$inst_id_n"],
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
 username   | _string_   | the name of the user being validated.    | No
 password   | _string_   | The user's password.                     | No

 
**RESPONSE**
```json
{
  "code" : 200,
  "name" : "$username",
  "token": {
      "val" : "$token_str",
      "expires_at" : {"$datetime"}
    }
 }
 ```

____
____

### Compute

This domain allows authenticated users (with an active access-token) to create and manage VM resources.

___

#### List Available Instances
Get a list of all available instances. Instances are returned as a list of dictionaries.

`GET /compute/`

**Parameters**

 Name       | Type       | Description                      | Optional
----------- | ---------- | -------------------------------- | ------------------
   token    | _string_   | Users temporary access token.    | No
   username | _string_   | Creator of instances returned.   | Yes (Defaults to "ALL")

    
**RESPONSE**
```json
{
  "code" : 200,
  "instances" : [
    { 
        "name" : "$inst_name_1",
        "id"   : "$inst_id_1",
        "ip"   : "$inst_ip_1",
        "creator" : "$creator_name_1",
        "status" : "$inst_status_1",
        "class"  : "$inst_class_1",
        "disk"   : "$inst_disk_1",
        "image"  : "$inst_image_id_1"
      },
      {"..." : "..."},
      {"..." : "..."},
    ]
 }
 ```

___

#### Get Specific Instance
Get a list of all available instances. Instances are returned as a list of dictionaries.

`GET /compute/{instance_id}`

**Parameters**

 Name       | Type       | Description                      | Optional
----------- | ---------- | -------------------------------- | ------------------
   token    | _string_   | Users temporary access token.    | No

    
**RESPONSE**
```json
{
  "code" : 200,
  "instance" : { 
        "name" : "$inst_name",
        "id"   : "$inst_id",
        "ip"   : "$inst_ip",
        "creator" : "$creator_name",
        "status" : "$inst_status",
        "class"  : "$inst_class",
        "disk"   : "$inst_disk",
        "image"  : "$inst_image_id"
      }
 }
 ```

___

#### Create New Instance
Create a new Virtual-Machine instance. As of right now the only provider is Digital Ocean, that might change in the near future.

`POST /compute/`

**Parameters**

 Name         | Type       | Description                           | Optional
------------- | ---------- | ------------------------------------  | ------------------
   token      | _string_   | Users temporary access token.         | No
instance_name | _string_   | Chosen name of the instance (unique)  | No
    image     | _string_   | ID of a boot-image (custom or public) | Yes (defaults to Ubuntu 14.04 x86)
    class     | _string_   | Chosen name of the instance (unique)  | YES (defaults to 1GB/30GB DO Inst)      
    Provider  | _string_   | Provider ID Tag (not used currently)  | Yes (defaults to "DO")


    
**RESPONSE**
```json
{
  "code" : 200,
  "instance" : { 
        "name" : "$inst_name",
        "id"   : "$inst_id",
        "ip"   : "$inst_ip",
        "creator" : "$creator_name",
        "status" : "$inst_status",
        "class"  : "$inst_class",
        "disk"   : "$inst_disk",
        "image"  : "$inst_image_id"
      }
 }
 ```

___

#### Delete VM Instance
Deletes a VM instance. Root user can delete any instance, other users can only delete their own.

`DELETE /compute/{instance_id}`

**Parameters**

 Name         | Type       | Description                                            | Optional
------------- | ---------- | -----------------------------------------------------  | ------------------
   token      | _string_   | Users temporary access token.                          | No
take_snapshot | _bool_     | Will cause the instance to be imaged before deletion.  | Yes (default = False)

    
**RESPONSE**
```json
{
  "code" : 200,
  "instance" : { 
        "name" : "$inst_name",
        "id"   : "$inst_id"
      }
 }
 ```

____
____

### Snapshots

This domain allows authenticated users (with an active access-token) to create and manage VM resources.

___
