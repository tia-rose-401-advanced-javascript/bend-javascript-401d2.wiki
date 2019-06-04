* Basic router only needs two files: server.js and package.json
* Express router = basic mini express app
* express.Router() = apply routes to it and tells our app to use those routes
   * Can create multiple
   * Allows us to make out modular and flexible
* Route middle-ware = does something before a request is processed
   * ex. checking if a user is authenticated
* router.use() = defines middle-ware
   * Applied to all the requests
   * The order you place your middle-ware and routes is very important
       * EVERYTHING HAPPENS IN THAT ORDER
* body-parser = used to parse the body of requests which have payloads attached to them
* cookie-parser = parses cookie header and populate request cookies with an object keyed by cookie names
* express-session = creates a session middle-ware with the given options