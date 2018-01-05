Here is the Backend API Documentation.
There are some examples written in the documentation.
You can also see some examples in [this](https://github.com/bounswe/bounswe2017group4/blob/master/group4API.postman_collection.json) file which is exported from POSTMAN.


# Endpoints

## Verify Admin[GET]

**Parameters:**

* name(required)
* password(required)

**Request:**

`http -a username:password http://18.194.230.124:8000/isAdmin?name=admin&password=123456

**Response:**

Code: 200, OK

```
true
```

## Get all Ratings of a Book [GET]

**Parameters:**

* book_id(required)

**Request:**

`http -a username:password http://18.194.230.124:8000/getRatings?book_id=1

**Response:**

Code: 200, OK

```
{
    "ratings": [
        {
            "user": {
                    "name": "Mert",
                    "password" : "",
                    "created_at" : ""2017-12-01T18:00:00Z",
                    "telegram_id" : "1"
             },
             "rating" : "5"
          
        },
        {
            "user": {
                    "name": "Tuna",
                    "password" : "",
                    "created_at" : ""2017-11-28T18:00:00Z",
                    "telegram_id" : "2"
             },
             "rating" : "4"
        }
    ]
}
```

### Get all Comments of a Specific Book [GET]

**Parameters:**

* id (required)

**Request:**

`http -a username:password http://18.194.230.124:8000/getComments?book_id=1

**Response:**

Code: 200, OK

```
{
    "ratings": [
        {
            "user": {
                    "name": "Mert",
                    "password" : "",
                    "created_at" : ""2017-12-01T18:00:00Z",
                    "telegram_id" : "1"
             },
             "comment" : "This book is amazing"
          
        },
        {
            "user": {
                    "name": "Tuna",
                    "password" : "",
                    "created_at" : ""2017-11-28T18:00:00Z",
                    "telegram_id" : "2"
             },
             "comment" : "Absolutely fanstastic"
        }
    ]
}
```
### Get all States [GET]

**Parameters:**

* None

**Request:**

`http -a username:password http://18.194.230.124:8000/getStates/

**Response:**

Code: 200, OK

```
{
    "states": [
        {
            "id": 1,
             "description" : "start_message"
          
        },
        {
            "id": 2,
             "description" : "ask_name"
          
        },
        {
            "id": 3,
             "description" : "meeting_user"
          
        }
    ]
}
```
### Get all Edges [GET]

**Parameters:**

* None

**Request:**

`http -a username:password http://18.194.230.124:8000/getEdges/

**Response:**

Code: 200, OK

```
{
    "edges": [
        {
            "id": 1,
             "current_state_id":{
                    "id":1,
                    "description": "start_message"
              },
              "user_response": "accept",
              "next_state_id": {
                    "id":2,
                    "description": "ask_name"
              }
          
        },
        {
            "id": 2,
             "current_state_id":{
                    "id":2,
                    "description": "ask_name"
              },
              "user_response": "name",
              "next_state_id": {
                    "id":3,
                    "description": "meeting_user"
              }
          
        }
    ]
}
```

### Get all Responses [GET]

**Parameters:**

* None

**Request:**

`http -a username:password http://18.194.230.124:8000/getResponses/

**Response:**

Code: 200, OK

```
{
    "responses": [
        {
            "id": 1,
             "edge_id":{
                    "id":1
                    "current_state_id":1
                    "user_response": "accept",
                    "next_state_id":2
              },
              "chatbot_response": "Hello, I am book search chatbot. May I ask a few questions to offer you a better 
              service?"
              
              
          
        }
        
    ]
}
```