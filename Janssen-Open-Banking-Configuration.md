The Gluu Open Banking Identity Platform is a build on top of Janssen. It is a special variant that supports following open banking use cases:

* Dynamic Client Registration 
* Payment Authorization
* Identity - eKYC
* Client Initiated Authentication (mobile / out-of-band)   

It is a limited edition of Janssen, as it supports only those functionality required by banks. The other functionality required by general non-banking enterprises are disabled with the goal to reduce the security surface area to make the platform easy to deploy, easy to keep up to date, and easy to rollout new features with zero downtime.  

Cloud native is essential for auto-scaling, high availability, and operational automation so this is a cloud native distribution. However, for development and testing we also support its VM distribution.

The subsequent parts of this section cover details on its installation, configuration and settings related to the registering an OpenID client,[Pushed authorization requests (PAR)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-par-07), [JWT Secured Authorization Response Mode (JARM)](https://github.com/JanssenProject/docs/issues/24) and MTLS. 

The Gluu Open Banking Identity Platform installation are covered in [installing Cloud Native distribution](https://gluu.org/docs/openbanking/install-cn/) and [installing VM distribution](https://gluu.org/docs/openbanking/installvm/).
