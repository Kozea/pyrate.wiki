**_This page describes the Pyrate API._**

# API
* [Users](PyRaTe-API#users)
    * [get all users](PyRaTe-API#get-users)
    * [get a user](PyRaTe-API#get-a-user)
* [Authentication](PyRaTe-API#authentication)
    * [register](PyRaTe-API#register)
* Algorithmes
* Categories
* Corpus
* Train
* Generate
* [Others](PyRaTe-API#others)
    * [ping](PyRaTe-API#ping)

***

# Users
## get users
_**Description**_ : _List all users_  
:unlock: **[GET]**  `/api/users`

_**Parameters**_  
_None_

_**Responses**_
* 200
```
{
    "data": {
        "users": [
            {
                "created_at": "Thu, 23 Nov 2017 09:31:28 GMT",
                "email": "john.doe@example.com",
                "id": 1,
                "username": "JohnDoe"
            }
        ]
    },
    "status": "success"
}
```   

## get a user
_**Description**_ : _Get a user from an id_  
:unlock: **[GET]**  `/api/users/{userId}`

_**Parameters**_  

| Name   | Type    | Description |
| ------ | ------- | ----------- |
| userId | integer | User ID     |

_**Responses**_
* 200 : 
```
{
    "data": {
        "created_at": "Thu, 23 Nov 2017 09:31:28 GMT",
        "email": "john.doe@example.com",
        "username": "JohnDoe"
    },
    "status": "success"
}
```   
* 404
```
{
    "message": "User does not exist",
    "status": "fail"
}
```

# Authentication
## register
_**Description**_ : _Register a user_  
:unlock: **[GET]**  `/api/auth/register`

_**Parameters**_  

| Name     | Type    | Description   |
| ------   | ------- | ------------- |
| username | string  | Username      |
| email    | string  | User e-mail   |
| password | string  | User password |

_**Responses**_
* 201 : 
```
{
    "auth_token": "-- JWT --",
    "message": "Successfully registered.",
    "status": "success"
}
```   
* 400 : 

➡ User already exists
```
{
    "message": "Sorry. That user already exists.",
    "status": "error"
}
```

➡ Invalid payload
```
{
    "message": "Invalid payload.",
    "status": "error"
}
```
    
# Others
## ping
_**Description**_ : _Just a sanity check_  
:unlock: **[GET]**  `/api/ping`

_**Parameters**_  

_None_

_**Responses**_
* 200 : 
```
{
    "message": "pong!",
    "status": "success"
}
```   
