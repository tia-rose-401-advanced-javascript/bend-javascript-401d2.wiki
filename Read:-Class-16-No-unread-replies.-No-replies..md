* Basic authentication a request contains a header field of the form:
   * Authorization: Basic <credentials>
       * The base64 encoding of an id and password joint by a single colon
   * Simplest technique since it does not require cookies, session identifiers or login pages
   * Not encrypted or hashed in any way
   * Used in conjunction with https to provide confidentiality.
   * Since the BA field has to be sent in the header, the web browser needs to cache credentials for a reasonable period of time to avoid continually prompting the user for their log-in.
       * IE by default is 15 minutes
   * Server-side: to unauthenticated requests the server should return a header that contains a HTTP 401 Unauthorized status and a WWW-Authenticate field
        * WWW-Authenticate: Basic realm="User Visible Realm"
   * Client-side: to send authentication credentials to the server, can use the Authorization field 

JSON Web Token:
  * Securely transmits info between parties as a JSON object.
    * Can be verified and trusted because it is digitally signed
    * Can use a secret or a public/private key using RSA or ECDSA
    * Signed tokens: verify the integrity of the claims contained within it
    * Encrypted tokens: hide those claims from other parties
  * Use for Authorization and Information Exchange
  * Structure
    * Consists of three parts separated by dots
    * Header.Payload.Signature
       * Header = normally consists of two parts: the type of the token (JWT) and the signing algorithm being used (HMAC SHA256 or RSA)
          * “alg”: “HS256”
          * “typ”: “JWT”
       * Payload = contains the claims
         * Claims are statements about an entity (the user) and additional data
       * Types of claims:
         * Registered claims: Set of predefined claims which are not mandatory but recommended
             * Iss (issuer), exp (expiration time), sub (subject), aud (audience), and others
         * Public claims: defined at will by those using JWTs but should be defined in the IANA JSON Web Token Registry or as a URI containing collision resistant namespace
         * Private claims: custom claims created to share info between parties that agree on using them and are neither registered or public claims
         * “sub”: “123456”
         * “name”: “John Doe”
         * “admin”: true
      * Signature: must take the encoded header, the encoded payload, a secret, the algorithm specified in the header and sign that
        * HMACSHA256(
        * Base64UrlEncode(header) + “.” + base64UrlEncode(payload),secret)
        * Used to verify the message wasn’t changed along the way and in the case of private keys it can verify that the sender is who they say they are
