GSuite Identity Sychronizer synchronize accounts and groups managed by GSuite to LDAP. It can be used as authentication and authorization provider to practicaly any service that supports LDAP (e.g. [Gitlab](https://about.gitlab.com/), [Sonatype Nexus](http://www.sonatype.org/nexus/), [Artifactory](https://www.jfrog.com/artifactory/), [Jenkins](https://jenkins.io/), etc.) while user & group management is still managed by GSuite.

## Features

* Synchronize GSuite accounts or regular gmail accounts to LDAP
* Synchronize GSuite groups to LDAP groups
* Support for external users (gmail only)
* Synchronize LDAP password to GSuite (One password for everything)
* Synchronize name changes to LDAP
* Support to choose username from GSuite aliases
* Scheduled synchronizers (TODO)
