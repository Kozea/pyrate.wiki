**_This page describes the Pyrate API._**

All data is sent and received as JSON.  
  
Some routes need an authorization (🔒):  
* The **Authorization** header value should be `Bearer <JWT>`.  
* The token is provided by `register` or `login` routes.

# API
* [Users](PyRaTe-API#users)
    * [get all users](PyRaTe-API#get-users)
    * [get a user](PyRaTe-API#get-a-user)
* [Authentication](PyRaTe-API#authentication)
    * [register](PyRaTe-API#register)
    * [login](PyRaTe-API#login)
    * [logout 🔒](PyRaTe-API#logout-)
* [Algorithmes](PyRaTe-API#algorithmes)
    * [get algoritmes](PyRaTe-API#get-algoritmes)
* [Categories](PyRaTe-API#categories)
    * [get categories](PyRaTe-API#get-categories)
    * [get a category](PyRaTe-API#get-a-category)
    * [add a category 🔒](PyRaTe-API#add-a-category-)
    * [update a category 🔒](PyRaTe-API#update-a-category-)
    * [delete a category 🔒](PyRaTe-API#delete-a-category-)
* Corpus
* Train
* Generate
* [Others](PyRaTe-API#others)
    * [ping](PyRaTe-API#ping)

***

# Users
## get users
_**Description**_ : _List all users_  
**[GET]**  `/api/users`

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
**[GET]**  `/api/users/{userId}`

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
 **[POST]**  `/api/auth/register`

_**Parameters**_  

| Name     | Type    | Description   |
| ------   | ------- | ------------- |
| username | string  | Username      |
| email    | string  | User e-mail   |
| password | string  | User password |

_**Responses**_
* 201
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

## login
_**Description**_ : _Log in_  
**[POST]**  `/api/auth/login`

_**Parameters**_  

| Name     | Type    | Description   |
| ------   | ------- | ------------- |
| email    | string  | User e-mail   |
| password | string  | User password |

_**Responses**_
* 200
```
{
    "auth_token": "-- JWT --",
    "message": "Successfully logged in.",
    "status": "success"
}
```   
* 400
```
{
    "message": "Invalid payload.",
    "status": "error"
}
```
* 404
```
{
    "message": "User does not exist.",
    "status": "error"
}
```
* 500
```
{
    "message": "Try again",
    "status": "error"
}
```   

## logout 🔒
_**Description**_ : _Log out_  
**[GET]**  `/api/auth/logout`

_**Parameters**_  

_None_

_**Responses**_
* 200
```
{
    "message": "Successfully logged out.",
    "status": "success"
}
```   
* 401
```
{
    "message": "Signature expired. Please log in again.",
    "status": "error"
}
```
* 403
```
{
    "message": "Provide a valid auth token.",
    "status": "error"
}
```

# Algoritmes
## get algoritmes
_**Description**_ : _List all available algorithmes_  
**[GET]**  `/api/algorithmes`

_**Parameters**_  
_None_

_**Responses**_
* 200
```
{
    "data": {
        "algorithmes": [
            {
                "label": "markovify",
                "training": {
                    "category_id": 1,
                    "last_train": "Thu, 23 Nov 2017 09:51:46 GMT"
                }
            },
            {
                "label": "MarkovChain",
                "training": null
            }
        ]
    },
    "status": "success"
}
``` 

# Categories
## get categories
_**Description**_ : _List all categories_  
**[GET]**  `/api/categories`

_**Parameters**_  
_None_

_**Responses**_
* 200
```
{
    "data": {
        "categories": [
            {
                "id": 1,
                "label": "romans"
            },
            {
                "id": 2,
                "label": "articles"
            },
            {
                "id": 3,
                "label": "rapports"
            }
        ]
    },
    "status": "success"
}
``` 
## get a category
_**Description**_ : _Get a category from an id_  
**[GET]**  `/api/categories/{catId}`

_**Parameters**_  

| Name   | Type    | Description |
| ------ | ------- | ----------- |
| cat Id | integer | Category ID |

_**Responses**_
* 200
```
{
    "data": {
        "label": "romans"
    },
    "status": "success"
}
```   
* 404
```
{
    "message": "Category does not exist",
    "status": "fail"
}
```
## add a category 🔒
_**Description**_ : _Add a category_  
 **[POST]**  `/api/categories`

_**Parameters**_  

| Name     | Type    | Description                              |
| ------   | ------- | ---------------------------------------- |
| label    | string  | Category label                           |
| private  | boolean | Is a private category (not used for now) |

_**Responses**_
* 201
```
{
    "message": "\"romans\" was added!",
    "status": "success"
}
```   
* 400 :

➡ Category already exists
```
{
    "message": "Sorry. The category \"romans\" already exists.",
    "status": "fail"
}
```

➡ Invalid payload
```
{
    "message": "Invalid payload.",
    "status": "error"
}
```

## update a category 🔒
_**Description**_ : _update a category_  
 **[PUT]**  `/api/categories/{catId}`

_**Parameters**_  

| Name            | Type    | Description     |
| --------------- | ------- | --------------- |
| catId _(path)_  | integer | Category ID     |
| label _(body)_  | string  | Category  label |

_**Responses**_
* 200
```
{
    "message": "Category was updated!",
    "status": "success"
}
```   
* 400
```
{
    "message": "Invalid payload.",
    "status": "error"
}
```
* 401
```
{
    "message": "You do not have permission to delete this category.",
    "status": "error"
}
```
* 404
```
{
    "message": "Category 4 does not exist.",
    "status": "error"
}
```

## delete a category 🔒
_**Description**_ : _Delete a category_  
 **[DELETE]**  `/api/categories/{catId}`

_**Parameters**_  

| Name     | Type    | Description   |
| ------   | ------- | ------------- |
| catId    | integer | Category ID   |

_**Responses**_
* 200
```
{
    "message": "Category 4 deleted.",
    "status": "success"
}
```   
* 400
```
{
    "message": "Invalid payload.",
    "status": "error"
}
```
* 401
```
{
    "message": "You do not have permission to delete this category.",
    "status": "error"
}
```
* 404
```
{
    "message": "Category 4 does not exist.",
    "status": "error"
}
```

# Others
## ping
_**Description**_ : _Just a sanity check_  
**[GET]**  `/api/ping`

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
