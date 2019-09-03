# Services
The Services folder is where all the authentication is done and where has its utility functions and its keys. it contains 4 files

* Keys.js
* Utility_functions.js
* passport_setup.js
* twit.js

## Keys.js

The keys.js file contains two objects, one for express-sessions and one for twitter authentication:

~~~javascript
module.exports = {

    twitter : {

        TWITTER_CONSUMER_KEY : "Insert Your data",
        TWITTER_CONSUMER_SECRET : "Insert Your data",
        ACCESS_TOKEN : "Insert Your data",
        ACCESS_TOKEN_SECRET : "Insert Your data"

    },

    SECRET : "Insert Sessions Secret you prefer"

};
~~~

The twitter parameters can be obtained for your app on the [Twitter Developer Page](https://developer.twitter.com/), all you have to do to apply is login with your twitter account and register your app. The Secret on the other hand is used to encrypt your cookies created with express sessions.

## Utility_functions.js
There are two utility functions within this file, the first is a random id generator for our mongodb, so that the app can have an id to (in future updates of the project) recognize maybe users that use the same IP address for example. 

~~~javascript
const  guid_generator =  function(){
    var S4 = function() {
       return (((1+Math.random())*0x10000)|0).toString(16).substring(1);
    };
    return (S4()+S4()+"-"+S4()+"-"+S4()+"-"+S4()+"-"+S4()+S4()+S4());
}
~~~

The second function has an array of strings from witch it picks a random value and selects one, so that the app can schedule tweets.

## Passport_setup.js

The Passport_setup file uses passport and passport-twitter to authenticate the user to the app. All passport really does is generate the post request on the app's behalf. Normally for a twitter request you need 7 parameters 

Here's an example request:

> curl -XPOST 
>  --url 'https://api.twitter.com/1.1/statuses/update.json?status=hello' 
>  --header 'authorization: OAuth
>  oauth_consumer_key="oauth_customer_key",
>  oauth_nonce="generated_oauth_nonce",
>  oauth_signature="generated_oauth_signature",
>  oauth_signature_method="HMAC-SHA1",
>  oauth_timestamp="generated_timestamp",
>  oauth_token="oauth_token",
>  oauth_version="1.0"'

All passport does is handle the request whilst generating the nonce, the signature and the timestamp and to do so it uses the passport-twitter strategy (Trust Proxy must be set to false for oAuth 1.0A).

The callback of the passport authentication will give the app access to acess_token and refresh_token that will be stored in a user object structured in such way:

~~~javascript
var user = {
  access_token: null,
  refresh_token: null,
  profile:null,
  authorized:null
};
~~~

This object will be exported, and so will passport.

After access token and refresh token are saved in the app, the app checks if the user is already in the DB and if he's not the data of the profile is saved to the DB.

There are two more functions that are used by passport to serialize and deserialize users to and from the database.

### Twit.js

Twit.js is the file in which the app configs the Twit middleware, giving it the keys of the app and a timeout for HTTP requests.

~~~javascript
var T = new Twit({
  consumer_key:         Keys.twitter.TWITTER_CONSUMER_KEY,
  consumer_secret:      Keys.twitter.TWITTER_CONSUMER_SECRET,
  access_token:         Keys.twitter.ACCESS_TOKEN,
  access_token_secret:  Keys.twitter.ACCESS_TOKEN_SECRET,
  timeout_ms:           60*1000, //Timeout for HTTP requests
})
~~~

Twit gives us methods to post easily to the twitter API.