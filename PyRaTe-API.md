**_This page describes the Pyrate API._**

# API
* [Users](PyRaTe-API#users)
    * [get all users](PyRaTe-API#get-users)
    * [get a user](PyRaTe-API#get-a-user)
* Authentication
* Algorithmes
* Categories
* Corpus
* Train
* Generate
* Others

***

# Users
## get users
_**Description**_ : _List all users_  
**[GET]**  `/api/users`

_**Parameters**_  
none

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
                "username": "John Doe"
            }
        ]
    },
    "status": "success"
}
```   

## get a user
_**Description**_ : _Get a user from an id_  
**[GET]**  `/api/users/{userId}`

_**Parameters**_  

| Name   | Type    | Description |
| ------ | ------- | ----------- |
| userId | integer | User ID     |

_**Responses**_
* 200
```
{
    "data": {
        "created_at": "Thu, 23 Nov 2017 09:31:28 GMT",
        "email": "john.doe@example.com",
        "username": "John Doe"
    },
    "status": "success"
}
```   


