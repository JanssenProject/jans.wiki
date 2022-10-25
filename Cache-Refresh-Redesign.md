# Gluu 4 Current Functionality

blah blah

# New Requirements for Jans

* No filesystem persistence
* Plugin architecture
* Optional use of MQ for assured messaging
* Better audit logging
* Better tools to force refresh of a specific user

# Plugin Architecture

Currently, we detect changes by comparing hash values. It would be more efficient if we could listen for changes via other mechanisms. For example, opendj has a changelog, or a database could use triggers. I think we should abstract this change detection interface, and allow third parties to write plugins to extend it.

# Integrity Monitoring

How do we know if the source data gets out of sync with the data in the cache? If there is an error, there is the potential for the data to get out of sync. 