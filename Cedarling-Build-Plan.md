## MVP 

Each of these should be a single PR

* Define `init`, `authz`, and `log` interfaces which return `True`
* Log Startup message
* Read bootrap properties
* Parse Policies - both valid and invalid
* Parse Schema - both valid and invalid
* Parse access_token -- create access token and Client entity
* Parse id_token -- create id_token and User entity (or update User entity if it exists)
* Parse userinfo_token -- create userinfo and User entity (or update User entity)
* Evaluate positive authz request if User is allowed and return result
* Evaluate negative authz request if User is not allowed and diagnostics are returned
* Evaluate positive authz request if Client is allowed and return result
* Evaluate negative authz request if Client is not allowed and diagnostics are returned
* Test all authz combinations of results are correct: (user ok, client ok), (user ok, client not ok), (user not ok, client ok), (user not ok, client not ok)


