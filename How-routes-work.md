Routes are created in [server.js](https://github.com/NJIT-CLASS/frontend/blob/master/server/server.js#L227). You shouldn't have to touch that much unless you want to add variables to all the templates (which you can add by adding to the `options` object). That loops through all the routes located in [routes.js](https://github.com/NJIT-CLASS/frontend/blob/master/server/routes/routes.js). To add a route:
1. Create a file in `server/routes/route-configs` with the something like the following content:
```javascript
const handler = require('../route-handlers/about');

module.exports = {
    route: '/about',
    title: 'About',
    routeHandler: handler,
    access: {
        admins: true,
        instructors: true,
        students: true,
        loggedOut: false
    },
    icon: 'files-o',
    sidebar: true
};
```
This is the configuration for the route. All the keys in the object should be changed to reflect your actual route. The imported handler should be changed to match the handler file you create in the next step.

2. Create a handler file in `server/routes/route-handlers`. This file should export valid HTTP methods (so get, post, put, delete etc.). For example a handler's contents could look like this:
```javascript
exports.get = (req, res) => {
    res.render('template_name');
};

exports.get = (req, res) => {
    res.render('template_name_test');
};
```

3. Add the route name to the routes list in `server/routes/routes.js` in the `pages` list.

There is a convenience command that you can run that will automatically generate all of this. You can use it by running `npm run create-route`.