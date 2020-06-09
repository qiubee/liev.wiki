# Create a secure & structered web application

The following article describes the different actions taken to create a secure and well structured web application that can be deployed. In this article the dating app [*Liev*](https://github.com/qiubee/liev) has been used as example. The platform and framework that have been used are [Node.js](https://nodejs.org/) and [Express](https://expressjs.com/).

1. [**Backend structure**](#backend-structure)
   1. [Modules](#modules)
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

### Modules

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

#### Modules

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

