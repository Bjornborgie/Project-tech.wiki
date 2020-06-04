NPM is a package manager for node, the nice thing about NPM is that you decide what you want to download, so you don’t end up with a lot of features you don’t use. NPM installs packages of code that will help you with your project. The nice thing about this is that you don’t have to write a functionality because somebody already has written it for you. (“What is NPM and why do I need it?”, 2015)



### An example why packages are nice 

In my individual assignment, I have used and researched some NPM Packages. these NPM packages are a source for my Node.JS application. The first package I encountered was Body Parser. Body parser is a package that helps me with my parsing the data from the form to my Node JS application. 

#### how to request some data from a form without body-parser:

```
app.use(function( req, res, next ) {
  var data = '';
  req.on( 'data', function( chunk ) {
    data += chunk;
  });
  req.on( 'end', function() {
    req.rawBody = data;
    console.log( 'on end: ', data )
    next();
  }); 
}); 
```

(Martinin, 2015)



#### how to request some data from a from with body-parser:


```
function user(req, res) {

 let userObject = req.body.users

}
```


as seen is the code with body parser a lot easier! 

### The packages I use in my project:

#### body-parser 
The only alternative I could find was to build this package custom, there Express even integrated it in its standard download (Martinin, 2015)

#### dotenv
The alternative for dotenv is YNV but doting is the industry standard. And as seen in the downloads is YNV far less popular. (NPM, 2019)


#### ejs
I describe this at another page


#### express 
Alternatives for Express are Koa and Hapi but Express is supported by the most middleware is the industrial standard.  (Heemely, 2017)

#### express-session
Couldn’t find a good alternative for express sessions when you use Express


#### MongoDB
An alternative for the MongoDB NoSQL is DynamoDB developed by Amazone. I chose MongoDB because of the database is structured in a JSON kind of way. DynamoDB uses tables and rows a since I know how to work with JSON kind of documents will it be a lot easier to work with. (educba, 2020)


### Sources
educba. (2020, 30 mei). MongoDB vs DynamoDB | 5 Best Most Successful Differences To Learn. Geraadpleegd op 4 juni 2020, van https://www.educba.com/mongodb-vs-dynamodb/


NPM. (2019, 16 november). Npm: yenv. Geraadpleegd op 4 juni 2020, van https://www.npmjs.com/package/yenv

What is NPM and why do I need it? (2015, 10 augustus). Geraadpleegd op 4 juni 2020, van https://stackoverflow.com/questions/31930370/what-is-npm-and-why-do-i-need-it#:%7E:text=It%20helps%20with%20installing%20various,features%20you%20might%20never%20need.\

Heemely, K. (2017, 6 juli). Express vs Koa vs Hapi - Keeley Hammond. Geraadpleegd op 4 juni 2020, van https://keeleyhammond.com/node-framework-comparison/


Martinin, G. (2015, 1 juli). How would you access form data without using bodyParser? Geraadpleegd op 4 juni 2020, van https://stackoverflow.com/questions/31167532/how-would-you-access-form-data-without-using-bodyparser
