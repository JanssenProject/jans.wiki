For the following operating systems
  * SUSE Leap 15
  * RHEL 8
  * Ubuntu 20
  * Ubuntu 22

For the following database:
  * OpenDJ
  * MySQL
  * Postgres

This implies we need to do 12 test installations...

  * Install software according to the docs, including running setup
  * Review .well-known config files: openid, fido, uma, scim 
  * Start the TUI and use device-flow for login
  * Jans Tent: test login using password authentication, `acr=simple_password_auth`
  * Jans Tent: test Agama Project deployment, `acr=agama&agama_flow=qa1`
