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

Proposed agenda for Pre-release review meeting:

- A build is marked as a Release candidate couple of days in advance
- Testers need to test release candidate build against sanity tests and give status during the meeting
- Check that all changes that are part of this release have updated corresponding documentation, and provide status during this meeting
- Support function should be aware/briefed on upcoming changes as part of the release
- Release notes (not changelog) should be prepared in advance and reviewed in this meeting. Release notes should accompany release announcements on social media and community forums.
