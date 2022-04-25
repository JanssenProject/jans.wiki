* **Architecture Guide**
    * Platform Goal
    * Use Cases
    * Components
    * Key Management

***

* **Deployment and Planning Guide**
    * Persistence
    * Caching
    * Cloud Native
    * VM Cluster
    * VM Single Instance
    * Multi-tenancy
    * Benchmarking
    * Timeout Management (Sessions, Tokens, Applications)

***

* **Installation**
    * Setup / Initial Configuration
    * VM
        * Ubuntu 
        * EL 8 
        * Suse 
        * RHEL 8 FIPS DISA STIG
        * Dynamic Download
    * Cloud Native
        * Rancher Marketplace
        * Kubernetes - Local / Amazon / Google / MS / Open Shift 
    * CORS configuration

***

* **Upgrade Guide**
    * VM
        * Version upgrade paths
        * Backup
        * Rollback
    * Cloud Native
        * Version upgrade paths
        * Backup
        * Rollback

***

* **Reference**
   * Swagger / OpenAPI Documentation
   * Database Schema / Indexing / Operational Basics
        * LDAP
        * MySQL
        * Couchbase
        * Spanner
   * JSON Configuration / Properties
       * Auth Server
       * FIDO
       * SCIM
       * Auth Server
   * Javadocs
   * Kubernetes
       * Config and Secret Keys
       * Image Config Properties
           * Config Init
           * Auth Server
           * Config API
           * FIDO
           * SCIM
           * Client API
           * Persistence
           * Gluu Cert Manager
           * Gluu OpenDJ

***

* **Developer Guide**
    * [Interception Script Overview](https://github.com/JanssenProject/jans/wiki/Interception-scripts--(or--Custom-scripts))
    * Testing / [Debugging scripts](https://github.com/JanssenProject/jans/wiki/Debugging-a-custom-script)
    * Web Flows
    * [... List of Scripts ...](https://github.com/JanssenProject/jans/wiki/Interception-scripts--(or--Custom-scripts)#types-of-interception-scripts-in-jans-server) 

***

* **Auth Server**
    * OpenID Provider metadata
    * Supported cryptographic Algorithms
    * Key management and rotation
    * Reporting
        * Monthly active users
        * Failed / Successful authentications
        * Tokens issued
        * Counts of Users, Clients 
    * User Authentication
        * Pairwise / Public subject identifiers
        * id_token (include claims)
        * Consent
        * Forcing re-authentication
        * Web Applications
        * Mobile Applications
        * Single Page Applications
        * Non-web Devices (ROPW / Device Flow)
        * [Social Login](https://github.com/JanssenProject/jans/wiki/Social-logins)
            * Facebook
            * [Google](https://github.com/JanssenProject/jans/wiki/Social-Login-with-Google)
            * Apple
        * Inbound SAML
        * Registration
        * Forgot Password
            * Email
            * SMS
        * Multiple Sessions
        * [Adaptive Authentication](https://github.com/JanssenProject/jans/wiki/Adaptive-Authentication-scripts-(Person-Authentication-scripts))
        * PKCS
        * CIBA
        * JARM
        * DPoP
        * MTLS
    * API Access Control
        * Access tokens: reference tokens versus value tokens (aka JWT's)
        * Client Credential Grant Flow
        * Using scopes to manage extent of Access
        * Adding claims into access tokens
        * Software Statements: trusted client registration
        * Using OAuth with API Gateways
        * Using OPA and access tokens
        * Swagger / OpenAPI best practices for security
    * Client Management
        * Client metadata table 
        * Client Registration 
        * Client Authentication
        * Access Tokens
        * Refresh Tokens
        * Scopes (OpenID, OAuth, Dynamic, Spontaneous)
        * Redirect URIs
        * Grant Types
        * Software Statements
        * Sector Identifier
        * PAR
    * Logout
        * Front Channel
        * Back Channel
    * User Claims (Attributes)
        * Built-in claims
        * Adding custom claims
    * UMA
        * Introduction: When to use it
        * Non-browser UMA flows
        * Interacting with users via the claims gathering endpoint
    * International
        * Web Pages (Login, Consent etc)
        * Client Configuration (e.g. Display Name [#1057](https://github.com/JanssenProject/jans/issues/1057))
        * Scope descriptions

***

* **User Guide**
    * Custom Web Development
        * Protecting a website with mod_auth_openidc
        * AppAuth iOS
        * AppAuth Android
        * AppAuth JS 
        * Node + Jans
        * React + Jans
        * Angular + Jans
        * Spring Boot + Jans
        * Django + Jans
        * Flask + Jans
    * Applications
        * Rancher + Jans
        * Rocket + Jans

***

* **Config API**
    * Swagger
    * Configuration
    * Security
    * Logs
    * Monitoring

***

* **FIDO** 
    * Swagger
    * Configuration
    * Vendor metadata management
    * Key management / rotation
    * Logs
    * Monitoring
    * Support for USB authenticators
    * Support for platform authenticators
    * Support for Bluetooth authenticators
    * SCIM Extension

***

* **SCIM**
    * Swagger
    * Configuration
    * Logs
    * Monitoring
    * OAuth protection
    * Security considerations

***

* **Client API**
    * Overview
    * Swagger
    * Configuration
    * Logs
    * Monitoring
    * Key management

 
***

* **Cloud Native Operation Guide**
    * Logs
    * Health Check
    * Restarting pods
    * Secret management
    * Managing istio service mesh
 
***

* **VM Operation Guide**
   * Running setup
   * Backup
   * Logs
   * Checking service status
   * Restarting services
   * Managing key rotation
   * Certificates
   * Web services


*** 

* **Two-Factor Authentication Catalog**
    * Gluu Casa
    * FIDO / WebAuthn
    * OTP
    * SMS SMPP
    * SMS Twilio
    * Email
    * BioID
    * Whispeak
    * Duo Security
    * PingID
    * Deduce
    * PrivacyIdea
    * Vericlouds
    * Stytch
    * Transmit
    * 1Kosmos

***