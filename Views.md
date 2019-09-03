# Views

The views section is very straight forward. The app uses [ejs](https://ejs.co/) as a view engine.
The code is all basic html, css and js. Ejs can be very useful for example if you have to render dynamic data like, for example, the name of the user that has authenticated to your app.

The main reason why there even is the views page is to talk about the message page.

The message page implements with jquery and socket.io a websocket chat:

~~~javascript
        var socket = io();
        $("document").ready(function(){
          
          const ADDR = "http://127.0.0.1:3000";
  
          const front_end_socket = io.connect(ADDR);
  
          //Query to the DOM
          var output = document.getElementById("output");
  
          $("button").click(function () {
              
            var message = document.getElementById("message");
            var username = document.getElementById("username");
              front_end_socket.emit("chatmsg",{
                message:message.value,
                username:username.value
              });
          });
  
          //Listener for events on the client
          front_end_socket.on("chat", function(data){
              output.innerHTML += "<p><strong>" + data.username + ":</strong>" + data.message + "</p>"
          });
  
          });
~~~

This code first of all starts the websocket and then checks if the document is ready and then queries the DOM for the output element. We then have a username that can be edited but for default it will be the twitter name of the user, and a message box in which users can write messages. There is an event listener for the click and the message data is then sent onto the websocket and recieved by the server. The server then emits the message to all users that have a function that prints the User that sent the message followed  by the message itself.