[5 steps to rbac](https://www.csoonline.com/article/3060780/security/5-steps-to-simple-role-based-access-control.html)
* RBAC - role-based access control 
* assigning system access to users based on their role in an organization
* RBAC vs ACL (access control lists) vs ABAC (attribute-based-access control)
  * ACL defines access rights by a user or user group to a specific object, like a document - one department can change, other department just read
  * ABAC uses atrributes like user department, time of day, location of access and type of access required to determine access
* RBAC implementation
  1. Inventory systems
  2. Analyze workforce and create roles
  3. Assign people to roles
  4. Never make one-off changes
  5. Audit - periodically review roles
* tools to help with setting up RBAC: e.g. Microsoft Active Directory - built in roles to use as a starting point & idnetity management system to automate assignment of privileged based on role

[rback at Rackspace](https://support.rackspace.com/how-to/overview-role-based-access-control-rbac/)
* RBAC - secure method of restricting account access to authorized users - rackspace defines specific permissions - lets users perform actions based on their role
* account owner creates up to 100 users - each with own password, secret question and answer, and API key
* RBAC gives greater control over cloud resource use and alos gives an additional layer of security
* users - account owner and account user
  * account owner - primary contact, full permissions, single account owner for each account
  * account user - added by the owner and assigned specific product or account role
* role - level of access associated with account
  * roles available through RBAC:
    * multiple-product roles - full access, read-only access
    * custom roles - product:admin, product:creator, product:observer
    * account roles - billing:admin, billing:observer
* contact types - like tags - helps account owners manage users
    * primary - account owner
    * billing - one billing per account - no username assigned
    * administrative - for billing and payment users
    * technical - users who perform technical tasks
* benefits of implementing RBACK
  * minimize downtime and accidental changes to cloud resources
  * prevent unauthorized access by assigning each user own credentials
  * synchronize access with the functions of the user's job
* RBAC automatically activated when Rackspace account is activated and users are added

