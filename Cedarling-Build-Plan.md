## MVP 

Each of these should be a single PR

* Log Startup message
* Read bootrap properties
* Parse Policies - both valid and invalid
* Parse Schema - both valid and invalid
* Parse access_token -- create access token and Client entity
* Parse id_token -- create id_token and User entity (or update User entity if it exists)
* Parse userinfo_token -- create userinfo and User entity (or update User entity)
* Evaluate positive case if User is allowed and return result
* Evaluate negative case if User is not allowed and diagnostics are returned
* Evaluate positive case if Client is allowed and return result
* Evaluate negative case if Client is not allowed and diagnostics are returned

