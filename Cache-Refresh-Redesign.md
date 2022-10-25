# Gluu 4 Current Functionality

blah blah

# New Requirements for Jans

* No filesystem persistence
* Plugin architecture
* Optional use of MQ for assured messaging

# Plugin Architecture

Currently, we detect changes by comparing hash values. It would be more efficient if we could listen for changes via other mechanisms. For example, opendj has a changelog, or a database could use triggers. I think we should abstract this change detection interface, and allow third parties to write plugins to extend it.

# Integrity Monitoring