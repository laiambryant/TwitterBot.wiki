# Routes

The routes are very simple and are divided in three separate files, all using express.Router():

* auth_routes.js 
* profile_routes.js
* routes.js

### Auth Routes

Auth Route handles the routes for Passport, the authentication middleware with two routes:

~~~javascript
router.get("/twitter", passport.authenticate("twitter", {
  scope:["profile"]
}));
~~~

This first route uses passport to authenticate the user, using the twitter strategy (more about that in the services page) and defines the scope of the request, in our case it will be the profile.

~~~javascript

router.get('/twitter/callback', passport.authenticate('twitter', {failureRedirect: '/login'}),
  function(req, res) {
    // Successful authentication, redirect home.
    res.redirect('/profile/welcome');
  },

);

~~~
 
The second route handles the callback and redirects to /profile/welcome. ATTENTION: Should you want to replicate such function in your project you must give this second function the route you set up in your twitter develepoer account when requesting your user and access tokens.

### Profile Routes

The profile routes are simple, all they do is render the page that is requested if user is logged in, if user isn't logged in they redirect to the authentication page. Also the user object is sent with the request, to keep the user logged in.

The only exceptions are the "/msg" and "/tof" routes. The first i'll get into in the views page of the wiki, whilst the the second will be discussed now:

### The Red Thread of Fate

First of all an interesting thing: The name of this page is thread of fate, [here](https://en.wikipedia.org/wiki/Red_thread_of_fate) is a link to read more about it. It is linked to the purpose of the page.

~~~javascript
//Thread of fate
router.get("/tof",function(req,res){
    //If the user is not authenticated redirect to loginFailed
    if(!req.user){
        res.redirect("/profile/loginFailed");
    }else{
        res.render("thread_of_fate", {user:req.user} );
        
        try {
            //limit is 300 tweets/hour we could do 5 times more tweets if we wanted
            setInterval(() => {
                Tweet(Utilities.message_generator.apply());
            }, 1000*60/5);
        } catch (error) {
            Console.log(error);
        }
    }
});

var Tweet = function(Txt){
    var options = {
        status:Txt
    }
    twit.post ("statuses/update", options, function(err,data,res){
        if (err) console.log(err);
        else {            
            new Tw({
                created_at: data.created_at,
                id: data.id,
                id_str: data.id_str,
                text: data.text,
                entities: { 
                    hashtags: data.entities.hashtags,
                    symbols: data.entities.symbols,
                    user_mentions: data.entities.user_mentions,
                    urls: data.entities.urls 
                },
                
                source: data.source,
            
                user:{ 
                    id: data.user.id,
                    id_str: data.user.id_str,
                    name: data.user.name,
                    screen_name: data.user.screen_name,
                    location: data.user.location,
                    description: data.user.description,
                    created_at: data.user.created_at,
                    geo_enabled: data.user.geo_enabled,
                    verified: data.user.verified,
                    statuses_count: data.user.statuses_count,
                    profile_image_url:data.user.profile_image_url,
                    profile_image_url_https:data.user.profile_image_url_https,
                },
                
                retweet_count: data.retweet_count,
                favorite_count: data.favorite_count,
                favorited: data.favorited,
                retweeted: data.retweeted,
                lang: data.lang 
            }).save().then(()=>{
                console.log("tweet Saved");
            })

        }
    });
    
}
~~~

The "/tof" route is the route that starts the tweeting for the user and uses the [twit package](https://www.npmjs.com/package/twit) to tweet on the user's behalf with the Tweet() function that makes post requests to the twitter api, saving us time with nonces and the key encryptions. Once the function has posted the tweet, the tweet is then saved to the mongoDB server. Twitter authorizes 300 tweets/retweets per user every hour so we'll be scheduling tweets once every 12 seconds. We can't tweet the same message twice in a row so we use a function that picks a random tweet out of an array of possible tweets.

### Routes

The routes file handles basic routes (The main page for example). It also uses express.Router()