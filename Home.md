# Universal query builder for Hapi.js
Hapi-query-builder is an Hapi.js  plugin. It ambitious attempt to create a kind of "URL" to "Mongoose query" translator which provides a mongoose query for GET API. It provides facilities to the developer to pass query params in URL and get the mongoose query. 

#### The primary benefits of this plugin (currently) are:    
 * Ability to convert directory query params to mongoose get query.
 * Supports all get query command of mongoose (like- pagination and populate)
 * Automatically identify where condition and option from query params.
 * You can access mongoose query in request parameter with name "parsedQuery". It is object witch hold where and option keys.
 * For better experience use "mongoose-paginate-v2" npm package.


## Installation

You can add the module to your Hapi using npm:

```bash
 npm i hapi-query-builder --save
```

## Compatibility
node: >= 12.20.1,  
hapi: >= 18.x.x


## Quick start

In your Hapi apps `server` object simply add `hapi-query-builder` and also add the routes for your API as described on the hapijs.com site.

```Javascript
const Hapi = require('@hapi/hapi');

(async () => {
    try{
        const server = await new Hapi.Server({
            host: 'localhost',
            port: 3000,
        });

        await server.register({
            plugin: require('hapi-query-builder'),
            options: {
                defaultLimit: 20,
            },
        });

        server.route({
            method: 'GET',
            path: '/query',
            handler: function (request, h) {
                return {
                    query: request.parsedQuery,
                };
            },
        });

        await server.start();
        console.log('Server running at:', server.info.uri);
    } catch (err) {
        console.error(err);
        process.exit(1);
    }
})();
```

### Example 
You just pass query in query params form Front-end in request.
```
const axios = require('axios');

const response = axios.get('/user?email=example@email.com&$limit=10&$skip=1&$sort=updatedAt|-1');
```
You can get mongoose query in handler in hapi.js
```
 handler: function (request, h) {
   query: request.parsedQuery,          
 };


// example response
{"where":{"email":"example@email.com"},"options":{"lean":true,"offset":1,"limit":10,"sort":{"updatedAt":"-1"}}}
```

## Documentation
### Where    
Passing DB field name and match value without dollar symbol      
* _/api-path?field1=value&field2=value&.....fieldn=value_
* _Ex- /user?_id=5ff48a66070a2466418e6adc&email=example@email.com_   

### Select field value
Passing DB field name with space in $select     
_/api-path?$select=field1 field2 field3..... fieldn_     
_Ex- /user?$select=_id email title name_     

### Search with case sensitive
Passing DB field name and search value with pip operator in $search
_/api-path?$search=field|value_
_Ex- /user?$search=name|mohan_

### Search without case sensitive
Passing DB field name and search value with pip operator in $isearch
_/api-path?$isearch=field|value_
_Ex- /user?$isearch=name|Mohan_

### Populate
Passing modal with comma separated in $populate 
_/api-path?$populate=modal1,modal2,....modaln_
_Ex- /user?$populate=post,comment_

### Sort
Passing DB field name for shorting in $sort 
For Ascending pass value 1 and 
For Descending pass value -1
_/api-path?$sort=field|1_ or
_/api-path?$sort=field|-1_
_Ex- /user?$sort=updatedAt|1_ or 
_Ex- /user?$sort=updatedAt|-1_


## Thanks

I would like to thank all of you.

