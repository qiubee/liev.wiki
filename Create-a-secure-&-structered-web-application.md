The following article describes the different actions taken to create a secure and well structured web application that can be deployed. In this article the dating app [*Liev*](https://github.com/qiubee/liev) has been used as example. The platform and framework that have been used are [Node.js](https://nodejs.org/) and [Express](https://expressjs.com/).

1. [**Backend structure**](#backend-structure)
   1. [Route modules](#route-modules)
   2. [Middleware](#middleware)
   3. [Error Handling](#error-handling)
   4. [MVC model](#mvc-model)
2. [**Security**](#security)
   1. [HTTP Headers](#http-headers)
   2. [Ratelimiter](#ratelimiter)
   3. [Hashing](#hashing)
   4. [Authentication / Authorization](#authentication-/-authorization)
3. [**Deployment**](#deployment)
   1. [Deploy with Heroku](#deploy-with-heroku)
4. [**Resources**](#resources)

## Backend structure

A well built backend structure is vital for clean and readable code, and for understanding the app structure. The following topics describe what actions you can take to build a clear backend structure.

### Route modules

#### What are modules?

A module is a piece of code with a particular function you can use elsewhere, in another code file. You can import code from another file to use it in your own code file and export code you've created yourself and use it in another code file. When you want to use code from a module you use the `import` statement. When you want to use the code you created in a file and want to use it in another file you export the code. To do that you use the `export` statement.

Using this method we can divide code into seperate files that each have their own function. This way you create a clear overview with each module built for a particular purpose.

##### Import & export example

The following code shows an example of creating a module, exporting the code and importing it in a new JavaScript file. This example uses the ECMAScript 6 version of importing and exporting code, mainly used client-side.

First we create a file that exports a name.

```javascript
const name = "Brian";

export { name };
```

We save this file as `name.js`. This is now a module. Now we can import the module we just created inside a new JavaScript file.

```javascript
import { name } from "./name.js";

console.log(name);
// -> Brian
```

When we log the name, it shows *Brian*.

#### Node.js modules

In Node.js the import and export statements are slightly different. Instead of using the ECMAScript 6 version of importing and exporting code it uses CommonJS syntax.

To import a module you use the `require()` statement. To export you use `exports`. If you have a single function you want to export as a module, you can use `module.exports`. If there are multiple functions you may want to export using `exports`.

##### Node.js import & export example

The following code shows an example of creating a module, exporting the code and importing it in a new JavaScript file. This example uses the CommonJS version of importing and exporting code, mainly used server-side.

First we create a file that exports a name.

```javascript
const name = "Brian";

module.exports = name;
```

We save this file as `name.js`. This is now a module. Now we can import the module we just created inside a new JavaScript file.

```javascript
const name = require("./name.js");

console.log(name);
// -> Brian
```

When we log the name, it shows *Brian*.

#### Using route modules in Node.js

Route modules are files with functions for a dedicated route. You can use those files in your Node.js application or use a dedicated router file as [middleware](#middleware) (shown in the example below) to let the application know what to do when a user navigates to a page or sends information to the server. This way you have different files each handling a specific route. It also makes your code better readable, because it isn't written in a single file which can get quite large pretty fast.

In the example shown below I use route modules in the router file, which handles the actions taken when a user navigates to a different page on the website.

To use the Express router I imported the router module. I required Express. To get the Router object for handling routing I used `.Router()` which only imports the router.

To use the router I've made several GET requests to the homepage, login and signup pages. Inside the get requests I stated the route path it will look for and instead of using a function on each request I use modules: a login module to handle the GET request to /login, a signup module to handle the GET request to /signup and the index module to handle the GET request to the index page of the website. I imported all the modules before using it in the router and by doing it this way I have seperated the code for each route.


```javascript
// Section of code used in the router.js file

// importing the Router object
const router = require("express").Router();

// The router modules
const index = require("./controllers/index"),
 login = require("./controllers/login"),
 signup = require("./controllers/signup"),

// using the modules in the requests router
router.get("/", index)
 .get("/login", login.get)
 .get("/signup", signup.get)

// exporting the router as a module
module.exports = router;
```

### Middleware

#### What is middleware?

Middleware is a function that can interacts with the `request` and `response` objects received when a user sends a browser request to the server. The `request` object contains information that tells the server what page has been requested by the browser. The `response` object contains the information that the server has send back to the browser containing the actual page and / or information about the status of the response. When you create middleware you process what the server has to to with the request and what it has to send back to the browser.

#### Middleware used in the dating app

Inside the server.js code file below you can see that a module `errorHandler` has been used in the application. To use the middleware I use `app.use()` with inside the parenthesis the `errorHandler` function. Now on every request it will use the `errorHandler` function when an error has been occured.

```javascript
// Section of code used in the server.js file

// importing express and the modules that will be used as middleware
const express = require("express");
const router = require("./routes/router");
const errorHandler = require("./routes/errorHandler");

// creating the express app
const app = express();

app.set("view engine", "hbs")
	//
	.use(router) // the middleware used to handle routing
	.use(errorHandler) // the middleware used to handle errors
	.listen(port, function () {
		console.log(`Listening on port \u001b[1m\u001b[36m${port}\u001b[0m\n\u001b[1m\u001b[32m${host}:${port}\u001b[0m`);
	});
```

To see how error handling and the `errorHandler` function works, you can read the [Error handling](#error-handling) section below. For more information on how the `router` function works, you can read [Using modules in Node.js](#using-modules-in-node.js).

### Error handling

#### What does error handling mean?

Error handling is the process of dealin with errors. There are different error codes you can encounter when a request has been sent to the server. On each response there is a HTTP response code. The following list shows which HTTP codes are most common:

| Status code | information | explanation |
| -- | -- | -- |
| 200 | OK | This indicates that everything so far is OK and that the client should continue the request. |
| 304 | Not Modified | This indicates that the response has not been modified, so the client can continue to use the same cached version of the response. |
| 404 | Not Found | This indicates that the server can not find the requested resource.|
| 500 | Internal Server Error | This indicates that the server has encountered a situation it doesn't know how to handle. |

In Express you mostly encounter the `404` and the `500` errors. A `404` error means that the page a user requested does not exist and the server can't give anything back that has not been defined. A `500` error means that something on the server has gone wrong and doesn't know what to do.

#### Handling the errors

In Express you there is a function that can pass errors. When you create a function with the `err` (error) and `next` parameters, you create a error handling function. The following code is an example of a error function:

```javascript
app.use(function (err, req, res, next) {
  console.error(err)
  res.status(500).send('Something broke!')
})
```

In the dating app I created a error handling module that is handling each error code. Inside the `errorHandling.js` file I made the error handler.

```javascript
function errorHandler (err, req, res, next) {
	if (!err.status) {
		err.status = 500;
	}
	console.log(err);
	switch (err.status) {
	case 404:
		return res.render("error", {
			title: "This page is empty"
		});
	case 500:
		return res.send("500 - Server error");
	}
}

module.exports = errorHandler;

```

When a page doesn't exist I send back a page with the message that the page does not exist. When there is an unkown error status it will set the status to 500 and will send back the text *500 - Server error* to the client.

### MVC model

## Security

To make your application more secure against possible scripting attacks or malicious intent you have to make sure your security is set up. The following topics describe what you can do to add security in your code.

### HTTP Headers

### Ratelimiter

### Hashing

#### What is hashing?

Hashing is a method where a computer converts and is mixing an input to a string with letters and numbers with a specific length.

#### Why use hashing?

To use hashing on content you can be sure the piece of content is uniquely identifiable, meaning if the content has been edited and hashed it will create a different hash string. Hashing is also used because it is irreversable, meaning you can't get the same hash with a different hash function used to hash the input. It has to be precisely the same hash function the input has been hashed with.

#### Use hashing to store a sensitive information

When creating an application with authentication features you have to store sensitive information like a password. With the hashing method you can create a unique string hash and hide the real password in the hash string. By saving the hash in a database you leave the risk of storing plain text password which is a security risk.

#### How to hash a password in Express

To hash a string you can use a package that does the hashing for you. I used [Bcrypt](https://www.npmjs.com/package/bcrypt) has the hashing package. Bcrypt helps you to change passwords into hash strings. In the example below you can see Bcrypt implemented inside the signup controller.

```javascript
// Section of code used in the signup.js (controller) file

// import the bcrypt module
const { genSalt, hash } = require("bcrypt");

// this function creates a hash from a string and returns the hash
async function hashString (string) {
	try {
		const salt = await genSalt();
		const hashed = await hash(string, salt);
		return hashed;
	} catch (err) {
		console.error(err);
	}
}

async function post (req, res) {
	// the email and password are stored in the request body
	const user = req.body
	// ...
	// the password string is stored inside user.password
	// then the password is passed to the hashString function
	// the returned hash string is stored in the password variable
	const password = await hashString(user.password[0]);
}
```

With this code I created a function that hashes a string input. When a user sends a form with an email and password to the server, then the `post` function will store these credentials to the database. To hash the password I have to get the password from the body. I do that with `user.password[0]`. Then I pass the user password to the `hashString` function and bind the returned hash to the password variable. Inside the function you "salt" the password, meaning the amount of times the password will get mixed up. How higher the salt, the more times it has created a different. With the password hashed I can now store the hash in the database without the password being human readable. Because Bcrypt has the ability to retrieve the original content from the hash it's possible to check when a user logs in if the credentials are correct.

### Authentication / Authorization

## Deployment

When your done building your application you possibly want it to be accessible for anyone to use your application. The following topic describes how you can deploy your application so anyone can visit your application.

### Deploy with Heroku

## Resources

The resources used for the topics are listed here.

### Backend structure

Resources used in topics about the backend structure.

#### Route modules

* [Javascript: Import & Export](https://www.robinwieruch.de/javascript-import-export/)
* [ES6 Modules and How to Use Import and Export in JavaScript](https://alligator.io/js/modules-es6/)
* [Route Handling - Express](https://expressjs.com/en/guide/routing.html#express-router)
* [Importing and creating modules - MDN](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction#Importing_and_creating_modules)
* [Creating route handlers](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction#Creating_route_handlers)

#### Middleware

* [What is Middleware? A simple explanation.](https://medium.com/@jamischarles/what-is-middleware-a-simple-explanation-bb22d6b41d01)
* [using Moddleware - Express](https://expressjs.com/en/guide/using-middleware.html)
* [What does middleware and app.use actually mean in Expressjs? - Stackoverflow](https://stackoverflow.com/questions/7337572/what-does-middleware-and-app-use-actually-mean-in-expressjs)

#### Error Handling

* [Error handling - Express Guide](https://expressjs.com/en/guide/error-handling.html)
* [Error Handling in Node.js](https://www.joyent.com/node-js/production/design/errors)
* [Error handling patterns in Express - Github Gist](https://gist.github.com/zcaceres/2854ef613751563a3b506fabce4501fd)
* [HTTP response status codes - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

#### MVC model

### Security

Resources used in topics about security.

#### HTTP Header

* [Content Security Policy - Stackoverflow](https://stackoverflow.com/questions/28300192/is-it-possible-to-block-remote-scripts-from-loading-inside-iframe)
* [Content Security Policy - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy)
* [CSP: A successful mess between hardening and mitigation - Speakerdeck](https://speakerdeck.com/lweichselbaum/csp-a-successful-mess-between-hardening-and-mitigation?slide=46)
* [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)

#### Ratelimiter

#### Hashing

* [Hashing passwords with Node.js and Bcrypt](https://www.abeautifulsite.net/hashing-passwords-with-nodejs-and-bcrypt)
* [What is Hashing? - Medium](https://medium.com/tech-tales/what-is-hashing-6edba0ebfa67)

#### Authentication / Authorization

* [Modern Token Authentication (JWT) in Node with Express](https://developer.okta.com/blog/2019/02/14/modern-token-authentication-in-node-with-express)
* [How to Manage Session using Node.js and Express](https://codeforgeek.com/manage-session-using-node-js-express-4/)
* [Securing your API’s using Node.je, Mongodb and JWT - Medium](https://medium.com/@joenjenga/securing-your-apis-node-js-using-jwt-46c5d5d99ccd)
* [Session vs Token Based Authentication - Medium](https://medium.com/@sherryhsu/session-vs-token-based-authentication-11a6c5ac45e4)
* [Authentication on the Web (Sessions, Cookies, JWT, localStorage, and more) - YouTube](https://www.youtube.com/watch?v=2PPSXonhIck)

### Deployment

Resources used in topics about deployment.

#### Deploy with Heroku
