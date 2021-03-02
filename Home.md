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



## Thanks

I would like to thank all of you.

