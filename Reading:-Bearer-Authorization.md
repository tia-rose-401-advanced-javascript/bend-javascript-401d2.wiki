JSON Web Tokens work?
  * Authentication
     * When a user successfully logs in a JSON Web Token is returned
     * When a user wants access to a protected route, the user agent should send the JWT in the Authorization header using the Bearer schema   
        * Authorization: Bearer <token>
     * If token is sent in the Authorization header, Cross-Origin Resource Sharing (CORS)  will not be an issue and does not use cookies
     * Benefits:
        * Smaller, more compact
           * A good choice to pass in HTML and HTTP
        * Can use a public/private key paid
        * Parsers are common
        * Used at Internet scale
  * Steps for how a JWT token is obtained and used
       *  The client requests authorization
       *  When authorization is granted, it provides the user with an access token
       *  The application uses that token so the user can access protected routes  
