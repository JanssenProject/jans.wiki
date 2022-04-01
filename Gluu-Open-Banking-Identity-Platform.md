The Gluu Open Banking Identity Platform is a build on top of Janssen. It is a special variant that supports following open banking use cases:

* Dynamic Client Registration 
* Payment Authorization
* Identity - eKYC
* Client Initiated Authentication (mobile / out of band)   

It is a limited edition of Janssen, as it supports only those functionality required by banks. The other functionality required by general non-banking enterprises are disabled.The goal is to reduce the security surface area to make the platform easy to deploy, easy to keep up to date, and easy to rollout new features with zero downtime.  

Cloud native is essential for auto-scaling, high availability, and operational automation so this is a cloud native distribution. However, for development and testing we also support its VM distribution.