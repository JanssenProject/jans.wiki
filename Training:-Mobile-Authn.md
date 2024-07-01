# Intro to Mobile Authn 

High level overview of the goals of this project: chain of custody from App Store to authz decision. 

![Cedarling-Overviews-Mobile-Simple](https://github.com/JanssenProject/jans/assets/3717101/d7fa8c6d-bda7-46e0-9f82-c6cd2da51b46)

# Dynamic Client Registration 

Using an SSA to obtain client credentials.

# First Party Native Authn

How to do a multi-step backchannel authn flow.

# FIDO Enrollment / Authn

How to register (new user) using passkeys or authenticate.

### Enrolment

![enrolment](https://github.com/JanssenProject/jans/assets/32794267/86341db6-682f-4acc-9a3f-9ba42967f30d)

### Authentication

![authentication](https://github.com/JanssenProject/jans/assets/32794267/8cf664db-7359-4fbb-bad1-4d0ee827dd4c)

# Tokens

How to obtain a normal OAuth token, and DPoP access tokens--requires token verifier to validate `htm` and `htu` against request.

# Hello World 

Build either an iOS or Android app that authenticates against a local Jans install. 

