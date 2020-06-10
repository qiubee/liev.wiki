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

A module is a code file you can use elsewhere, in another code file. You can import code from another file to use it in your own code file. You can also export code you've created yourself and use it in another code file. When you want to use code from another file you use the `import` statement. When you want to use the code you created in a file and want to use it in another file you export the code. To do that you use the `export` statement. With this method we can divide code into seperate files that each have their own function.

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

In Node.js the import and export statements are slightly different. Instead of using the ECMAScript 6 version of importing and exporting code it's using the CommonJS way. To import a module you use the `require()` statement. To export you use `exports`. If you have a single function you want to export as a module, you can use `module.exports`. If there are multiple functions you want to export you use `exports`.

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

#### Using modules in Node.js

Route modules are files with functions for a dedicated route. You can use those files in your Node.js application or use a dedicated router file as [middleware](#middleware) (shown in the example below) to let the application know what to do when a user navigates to a page or sends information to the server.

```javascript
// Section of code used in the router.js file
const router = require("express").Router();

// The router modules
const index = require("./controllers/index"),
 login = require("./controllers/login"),
 signup = require("./controllers/signup"),

// using the modules in the router
router.get("/", index)
 .get("/login", login.get)
 .get("/logout", logout)
 .get("/signup", signup.get)

// exporting the router as a module
module.exports = router;
```

### Middleware

### Error handling

### MVC model

## Security

To make your application more secure against possible scripting attacks or malicious intent you have to make sure your security is set up. The following topics describe what you can do to add security in your code.

### HTTP Headers

### Ratelimiter

### Hashing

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

#### Error Handling

* [Error handling - Express Guide](https://expressjs.com/en/guide/error-handling.html)
* [Error Handling in Node.js](https://www.joyent.com/node-js/production/design/errors)
* [Error handling patterns in Express - Github Gist](https://gist.github.com/zcaceres/2854ef613751563a3b506fabce4501fd)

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

#### Authentication / Authorization

* [Modern Token Authentication (JWT) in Node with Express](https://developer.okta.com/blog/2019/02/14/modern-token-authentication-in-node-with-express)
* [How to Manage Session using Node.js and Express](https://codeforgeek.com/manage-session-using-node-js-express-4/)
* [Securing your API’s using Node.je, Mongodb and JWT - Medium](https://medium.com/@joenjenga/securing-your-apis-node-js-using-jwt-46c5d5d99ccd)
* [Session vs Token Based Authentication - Medium](https://medium.com/@sherryhsu/session-vs-token-based-authentication-11a6c5ac45e4)
* [Authentication on the Web (Sessions, Cookies, JWT, localStorage, and more) - YouTube](https://www.youtube.com/watch?v=2PPSXonhIck)

### Deployment

Resources used in topics about deployment.

#### Deploy with Heroku

