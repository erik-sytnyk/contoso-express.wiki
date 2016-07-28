(need more details)

## Server

**controllers**
    controllers has route handler functions handler(req, res)

**repositories**
    has data access logic and additional business logic, it is ok to have some business logic in controller, but repository is more preferable place for that    

**helpers**
    helpers do specific tasks like (sending emails, handle errors, logging etc) 

**routes**
    routes map controller handlers to specific routes. They also specify additional route parameters, like is authentication required, which user roles has access to the route

**tasks**
    utility scripts like seed database or create build package

**views**
    server-side views (support layouts and partials). In Contoso Express they are used for Auth related pages. 

root (config/logger) 