* HTTP
  * Default port is 80, but others can be used
  * URLs = Uniform Resource Locators (URLs)
  * http:// - protocol
  * www.domain.com - host
  * :1234/ - port
  * path/to/resource? - resource path
  * a=b+x=y - query
* HTTP Verbs
  * GET - fetch an existing resource ; The URL contains necessary info the server needs to locate  and return the resource
  * POST - create a new resource; specifies the data for the new resource 
  * PUT - update an existing resource; May contain the updated data for the resource
  * DELETE
  * HEAD - similar to GET without the message body; Used to retrieve the server headers; generally to check if the resource has changed via timestamps
  * TRACE - used to retrieve the jumps that a request takes used for diagnostic purposes
  * OPTIONS - used to retrieve the server capabilities; On the client side -  can be used to modify the request based on the server support 
* Status Codes
  * 1xx - Informational Messages
  * 2xx - Successful
  * 3xx - Redirection
  * 4xx - Client Error
  * 5xx - Server Error
* Status code is important and tells the client how to interpret the server response
* Custom headers can also be created and sent by the client, they will be treated as entity headers by the HTTP protocol
* Request format -- Method [CRUD] SP[space] URI SP HTTP - Version CRLF
* Response format - HTTP Version SP Status-Code SP Reason-Phrase CRLF
* REST - Representational State Transfer = standards between computer systems on the web, making it easier for systems to communicate with each other