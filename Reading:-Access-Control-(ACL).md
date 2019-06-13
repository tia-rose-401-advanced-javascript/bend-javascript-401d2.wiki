* RBAC - Role-based access control
  * assigning system access to users based on their role in the organization
  * Dates back to 1970s
  * First formal model proposed in 1992
* Benefits:
  * systematic and repeatable
  * easier to audit user rights and correct issues that may arise
  * easy to implement

* ACL - Access control lists
  * defining access rights by a given user/group to a specific object
     * ex: the marketing department as access to edit marketing materials such as posters, publications. But the IT department has read-only access to those documents

* ABAC - Attribute-based access control
  * aka policy-based access control
  * attributes include: user department, time of day, location access, etc. to determine if user access should be granted
          
* Types of user for RBAC
  * Account owner - primary contact for the account and has full permissions to execute all capabilities for all products
  * Account user - a user who has been added by the account owner and has been assigned a spefici product or role
*  RBAC Roles
  * Multiple-product roles - grant access to resources that are associated with multiple products
    * Full access - permissions to create, read, update and delete resources 
    * Read-only access - permissions to view resources within multiple designated products
* Custom roles
  * Product:admin: can create, read, update, and delete resource for the designated product
  * Product:creator: can create, read, and updated for the specific product. Can not delete
  * Product:observer: can read the specific product. Read-only role        