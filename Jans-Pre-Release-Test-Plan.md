Before we release Jans, we run the following tests for each distribution / database combination:
  * Install software according to the docs, including running setup
  * Review .well-known config files: openid, fido, uma, scim 
  * Start the TUI and use device-flow for login
  * Jans Tent: test login using password authentication, `acr=simple_password_auth`
  * Jans Tent: test Agama Project deployment, `acr=agama&agama_flow=qa1`


