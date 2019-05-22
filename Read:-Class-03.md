* Review: A callback is a function that is to be executed after another function has finished executing

* Error-first callback:
     * The first argument of the callback is reserved for an error object
          * If an error occurred, it will be returned by the first err argument
     * The second argument is reserved for successful response data
          * If no error, then err is null and successful data is returned
* Asynchronous programming is made possible by using callbacks
     * Programming asynchronously is made easier by promises
* Mocking
     * The goal for mocking is to replace something we don't control with something we do
     * Uses:
         * Dependency Injuction
              * Passing it directly as an argument to the function you are testing 