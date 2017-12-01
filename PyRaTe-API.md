**_This page describes the Pyrate API._**

All data is sent and received as JSON.  
  
Some routes need an authorization (🔒):  
➡ The **Authorization** header value should be `Bearer <JWT>`.  
➡ The token is provided by `register` or `login` routes.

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
* [Corpus](PyRaTe-API#corpus)
    * [get all corpus texts](PyRaTe-API#get-all-corpus-texts)
    * [get texts for a corpus](PyRaTe-API#get-texts-for-a-corpus)
    * [add a corpus text 🔒](PyRaTe-API#add-a-corpus-text-)
    * [delete a corpus text 🔒](PyRaTe-API#delete-a-corpus-text-)
* [Train](PyRaTe-API#train)
* [Generate](PyRaTe-API#generate)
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
                "default_param": "phrases",
                "default_param_value": 5,
                "id": 1,
                "label": "markovify",
                "training": {
                    "category_id": 1,
                    "last_train": "Fri, 01 Dec 2017 10:24:24 GMT"
                }
            },
            {
                "default_param": "mots",
                "default_param_value": 50,
                "id": 2,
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
                "is_private": false,
                "label": "Romans",
                "owner_id": 1,
                "owner_username": "admin"
            },
            {
                "id": 2,
                "is_private": false,
                "label": "Articles",
                "owner_id": 2,
                "owner_username": "sam"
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
        "is_private": false,
        "label": "Romans",
        "owner_id": 1,
        "owner_username": "admin"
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

# Corpus
## get all corpus texts
_**Description**_ : _List all texts for all corpuses_  
**[GET]**  `/api/corpus`

_**Parameters**_  
_None_

_**Responses**_
* 200
```
{
    "data": {
        "texts": [
            {
                "category_id": 1,
                "creation_date": "Wed, 29 Nov 2017 10:43:34 GMT",
                "id": 1,
                "owner_id": 1,
                "owner_username": "admin",
                "title": "Les Misérables Tome 1"
            },
            {
                "category_id": 1,
                "creation_date": "Wed, 29 Nov 2017 10:47:22 GMT",
                "id": 2,
                "owner_id": 1,
                "owner_username": "admin",
                "title": "Notre Dame de Paris"
            },
            {
                "category_id": 2,
                "creation_date": "Wed, 29 Nov 2017 13:02:05 GMT",
                "id": 3,
                "owner_id": 2,
                "owner_username": "sam",
                "title": "Articles 1"
            }
        ]
    },
    "status": "success"
}
``` 
## get texts for a corpus
_**Description**_ : _List all texts for a given corpus category_  
**[GET]**  `/api/corpus/cat/{cat_id}`

_**Parameters**_  

| Name   | Type    | Description |
| ------ | ------- | ----------- |
| cat Id | integer | Category ID |


_**Responses**_
* 200
```
{
    "data": {
        "texts": [
            {
                "creation_date": "Wed, 29 Nov 2017 10:43:34 GMT",
                "id": 1,
                "owner_id": 1,
                "owner_username": "admin",
                "title": "Les Misérables Tome 1"
            },
            {
                "creation_date": "Wed, 29 Nov 2017 10:47:22 GMT",
                "id": 2,
                "owner_id": 1,
                "owner_username": "admin",
                "title": "Notre Dame"
            }
        ]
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
## add a corpus text 🔒
_**Description**_ : _Add a text to a corpus category_  
 **[POST]**  `/api/corpus`

_**Parameters** (form data)_  
* data

| Name     | Type    | Description       |
| -------- | ------- | ----------------- |
| catId    | integer | Category ID       |
| title    | string  | Text title        |

* file

_**Responses**_
* 201
```
{
    "message": "Text \"Les Misérables, Tome 1\" was added!",
    "status": "success"
}
```   
* 400 :
  
➡ Invalid payload
```
{
    "message": "Invalid payload.",
    "status": "error"
}
```
➡ No file part in request
```
{
    "message": "No file part.",
    "status": "fail"
}
```
➡ No file provided
```
{
    "message": "No selected file.",
    "status": "fail"
}
```
➡ File extension forbidden
```
{
    "message": "File extension not allowed.",
    "status": "fail"
}
```
➡ Existing file with the same title
```
{
    "message": "No selected file.",
    "status": "Sorry. A text with the same title already exists."
}
```
* 401
```
{
    "message": "You do not have permission to add a text in this category.",
    "status": "error"
}
```

## delete a corpus text 🔒
_**Description**_ : _Delete a text from a corpus_  
 **[DELETE]**  `/api/corpus/{textId}`

_**Parameters**_  

| Name     | Type    | Description   |
| ------   | ------- | ------------- |
| textId   | integer | text ID       |

_**Responses**_
* 200
```
{
    "message": "Corpus text 10 deleted.",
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
    "message": "You do not have permission to delete this text.",
    "status": "error"
}
```
* 404
```
{
    "message": "Text 4 does not exist.",
    "status": "error"
}
```

# Train
_**Description**_ : _train the select model for a selected category_  
**[POST]**  `/api/train`

_**Parameters**_  

| Name          | Type    | Description                  |
| ------------- | ------- | ---------------------------- |
| algo          | string  | Name of selected algorithm   |
| category_id   | integer | Category ID                  |


_**Responses**_
* 200
```
{
    "message": "'Model \"markovify\" trained. You can now generate texts.'",
    "status": "sucess"
}
```  
* 400 :   
  
➡ Selected algorithm does not exist
```
{
    "message": "Selected algorithm does not exist.",
    "status": "error"
}
```  
➡ Selected category does not exist
```
{
    "message": "Selected category does not exist.",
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
* 500
```
{
    "message": "Failed during model training. Please verify corpus texts.'",
    "status": "fail"
}
```

# Generate
_**Description**_ : _generate a text by the selected model for a selected category_  
**[POST]**  `/api/generate`

_**Parameters**_  

| Name          | Type    | Description                                |
| ------------- | ------- | ------------------------------------------ |
| algo          | string  | Name of selected algorithm                 |
| category_id   | integer | Category ID                                |
| length        | integer | Length*of generated text (not mandatory)   |

_**Responses**_
* 200
```
{
    "data": {
        "text": " -- generate text -- "
    },
    "status": "success"
}
```  
* 400 :   
  
➡ Selected algorithm does not exist
```
{
    "message": "Selected algorithm does not exist.",
    "status": "error"
}
```  
➡ Selected category does not exist
```
{
    "message": "The model is not trained. Please train it and retry.",
    "status": "error"
}
```  
➡ The model is not trained
```
{
    "message": "The model is not trained. Please train it and retry.",
    "status": "fail"
}
```
➡ No result
```
{
    "message": "No result, maybe the model must be re-trained and\or the corpus must be adjusted.",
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
* 500
```
{
    "message": "Failed during model training. Please verify corpus texts.'",
    "status": "fail"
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
