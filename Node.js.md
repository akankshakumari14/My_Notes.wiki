Node.js is a runtime environment that allows JavaScript to run outside the browser.

It is built on Chrome’s V8 engine and is commonly used for backend development.

### Installing Node.js

Download and install Node.js from [nodejs.org](https://nodejs.org/).


node -v   # Check Node.js version

npm -v    # Check npm version



### Running Your First Node.js Program

Create a file named app.js and write:


console.log("Hello, Node.js!");



### Run it using:

node app.js


### npm is used to install third-party packages.

### npm i se node modules folder mil jata 


### Create a Basic Server using http

 npm - node ke sath install hojata , http  - npm ke sath hi  install hojata , just require(import) kr lete apne js file mein .

const http = require('http');

const server = http.createServer((req, res) => {

    if (req.url == '/about') {

        res.end("About Page");

    }

    if (req.url == '/contact') {

        res.end("Contact Page");

    }

    else {

        res.end("Home Page");

    }

})

server.listen(3000);


### for run the above code we need only node js install in system and that file app.js where the above code written.


If we add other if condition then we need to start server again with written node app.js , so we need to install nodemon - using command (npx nodemon app.js), nodemon re-start server automatic  after any changes in code   




if we use some prebuilt code then we need to install that package  , go to [npmjs.com](https://www.npmjs.com/)  and search cat-me and in terminal ( npm i cat-me) command  ,   


ye command chlate hi ek node-modules, package-lock.json, package.json mil jata.



### Creating Server i.e use on production level using express

for this  install exress using command - npm i express

ye command chlate hi node modules(isme express package rhta aur v boht kuch),package,json(isme saare dependencies rhti ),package-lock.json(isme depencies ki full detail rhti) mil jayega.

express ke andr get method hota.




const express = require('express');

const app = express();

app.get('/', (req, res) => {

    res.send('Home Page  Welcome !');

})

app.get('/contact', (req, res) => {

    res.send('Contact Us');

})

app.listen(3000);


### html show krana using express

Template Engine (EJS) Use Karna

🔹 Step 1: EJS Install Karo

🔹 Step 2: Views Folder Create Karo


index.ejs


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dynamic Express Page</title>
</head>
<body>
    <h1>Welcome, <%= name %>!</h1>
</body>
</html>


server.js



const express = require('express');

const app = express();


// EJS ko Template Engine set karo

app.set("view engine", "ejs");

app.get('/', (req, res) => {

    res.render('index');

})



app.listen(3000);