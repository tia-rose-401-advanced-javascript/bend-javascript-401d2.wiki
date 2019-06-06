* router.param(name, callback)'
   * name = the name of the parameter
        * Is technically optional but not having it will break
   * Param callback functions are local to the router in which they are defined
        * Not inherited by mounted apps or routers
        * Will be triggered by route parameters defined on router routes
        * Will only be called once
   * Can use for validators for specific routes or for doing specific things on specific routes. We can hook into that life cycle and execute some piece of code   
Mongoose
  * Pre and Post hooks = middleware
     * Pre methods are executed one after another when each middleware calls next
     * Pre: If errors occur, mongoose will not run execute following middleware, but will pass an error to the callback
     * Post: executed after the hook method and all pre middleware is complete 
  * Types of middleware
     * Validate 
        * A pre save
        * If the validation rule is violated, save is aborted and the error is returned to the callback
     * Save
     * Remove
     * Init - Initializes documents after the document is delivered to JS