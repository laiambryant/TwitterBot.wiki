# Introduction
The api gives many methods to interact with the Database, retrieve and modify data, for examples go to [my postman API documentation](https://web.postman.co/collections/8114948-b581c4f0-2005-4e6d-ae55-f56821b15a87?workspace=e2341641-1082-4b8b-8450-b78968036cbb)

# Overview:
The API gives the users 7 GET methods (4 for Bots, 3 for Tweets), 1 POST, 1 PUT and 1 DELETE method (POST,PUT,DELETE only for Bots):

For PUT and POST Requests (Only available for bots) this is the model for the json:

~~~javascript
{
    my_id:{
        type:String,
    },

    username:{
        type:String
    },
    
    tw_id:{
        type:Number
    },

    tw_id_str:{
        type:String
    },

    tw_name:{
        type:String
    },

    tw_screen_name : {
        type:String
    },

    followers:{
        type:Number
    },

    friends:{
        type:Number
    }
}
~~~

# Methods

The following are the methods offered by the API.


### **GET** "api/bots" 

**What Does it do?** Return all bots

Possible error codes:
>           200:OK
>           204:NO CONTENT, when there are no bots available in the DB
>           408:REQUEST TIMEOUT, the timeout is 7 seconds
>           500:INTERNAL SERVER ERROR

### **GET**    "api/bots/names"

**What Does it do?** Return all bot names

Possible error codes:
>          200:OK
>          204:NO CONTENT, when there are no bots available in the DB
>          408:REQUEST TIMEOUT, the timeout is 7 seconds
>          500:INTERNAL SERVER ERROR

### **GET** "api/bots/ids"

**What Does it do?** Return all bot ids

Possible error codes:
>          200:OK
>          204:NO CONTENT, when there are no bots available in the DB
>          408:REQUEST TIMEOUT, the timeout is 7 seconds
>          500:INTERNAL SERVER ERROR

### **GET** "api/bots/search/:id"        

**What Does it do?** return bot corresponding to the id

Possible error codes:
>          200:OK
>          404:NOT FOUND, The id does not correspond to any of the bots stored in the database
>          408:REQUEST TIMEOUT, the timeout is 7 seconds
>          500:INTERNAL SERVER ERROR

### **GET** "api/tweets"        

**What Does it do?** Return all tweets

Possible error codes:
>          200:OK
>          204:NO CONTENT, when there are no tweets available in the DB
>          408:REQUEST TIMEOUT, the timeout is 7 seconds
>          500:INTERNAL SERVER ERROR

### **GET** "api/tweets/search/:tweet_id"        

**What Does it do?** Returns tweet corresponding to the id

Possible error codes:
>          200:OK
>          404:NOT FOUND, The id does not correspond to any of the bots stored in the database
>          408:REQUEST TIMEOUT, the timeout is 7 seconds
>          500:INTERNAL SERVER ERROR

### **GET** "api/tweets/searchUID/:user_id"
**What Does it do?** Returns all tweets from the user corresponding to the id
Possible error codes:
>          200:OK
>          404:NOT FOUND, The id does not correspond to any of the bots stored in the database
>          408:REQUEST TIMEOUT, the timeout is 7 seconds
>          500:INTERNAL SERVER ERROR

### **POST** "api/bots"
**What Does it do?** Creates a new Bot Instance in the DB. The body must contain json.
Possible error codes:
>          200:OK
>          408:REQUEST TIMEOUT, the timeout is 7 seconds
>          500:INTERNAL SERVER ERROR

### **PUT** "api/bots/:id"
**What Does it do?** Modifies the bot corresponding to the id 
Possible error codes: Modifies the 
>          200:OK
>          404:NOT FOUND, The id does not correspond to any of the bots stored in the database
>          408:REQUEST TIMEOUT, the timeout is 7 seconds
>          500:INTERNAL SERVER ERROR

### **DELETE** "api/bots/:id"
**What Does it do?** Deletes the bot corresponding to the id
Possible error codes:
>          200:OK
>          404:NOT FOUND, The id does not correspond to any of the bots stored in the database
>          408:REQUEST TIMEOUT, the timeout is 7 seconds
>          500:INTERNAL SERVER ERROR

# Authentication
At the time there is no autentication required, but in the future authentication could be certainly added

# Rate limit
The only limit is how many requests the server can handle... not a very smart idea but time is limited.