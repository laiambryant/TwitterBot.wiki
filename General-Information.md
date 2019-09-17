The app uses express to create a server and connects to mongoDB, to connect to your own mongoDB, just change the value of the CONNECTIONSTRING const in app.js.

To handle mongoDB I used mongoose (https://mongoosejs.com/) to help me with queries.

The Flow of the app is the following:
* A user authenticates though twitter
* The user then is presented with three choices
   * Enter The botnet
   * Enter The chat
   * Logout

The authentication is handled with [Passport.js](http://www.passportjs.org/) and with [passport-twitter](http://www.passportjs.org/packages/passport-twitter/), but we'll get into the specifics in the Services Page. Passport uses oAuth 1.0A, so to use the twitter authentication we also had to use [express-sessions](https://www.npmjs.com/package/express-session). Express Sessions creates a Session middleware with some useful options for cookies. To handle requests it uses express.router, to parse cookies it uses [cookie-parser](https://www.npmjs.com/package/cookie-parser), to parse json it uses [body-parser](https://www.npmjs.com/package/body-parser).

It also uses [Socket.io](https://socket.io/) to implement the WebSocket Chat. 