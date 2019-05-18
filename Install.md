Installation is pretty simple. Best and recommended way to run application is via docker compose. There are several docker-compose.yml templates for various scenarios. Anyway, there are [some steps](GSuite-configuration), that need to be done on GSuite site, before you start installation.

## Start application

Make sure you have installed [**docker**](https://docs.docker.com/engine/installation/) and [**docker compose**](https://docs.docker.com/compose/install/).

1. Download [docker-compose.yml](https://raw.githubusercontent.com/hlavki/gsuite-identity-sync/master/docker-compose.yml) for latest release.
1. Edit docker-compose.yml and set LDAP configuration based on your preferences in both services. Let's say we are setting up synchronization for G Suite domain `company.com`. We need to setup there properties:
    1. `SLAPD_BIND_DN=cn=admin,dc=company,dc=com` - username for LDAP
    1. `SLAPD_BASE_DN=dc=company,dc=com` - LDAP base DN
    1. `SLAPD_PASSWORD=changeme` - LDAP password
    1. `GSUITE_DOMAIN=company.com` - G Suite domain
    1. `GSUITE_CLIENT_ID=*******.apps.googleusercontent.com` - Google credentials client ID
    1. `GSUITE_CLIENT_SECRET=******` - Google credentials secret
    
1. Run `docker-compose up -d` and follow logs with `docker-compose logs -f`

#### Configuration

1. Login to [G Suite admin console](https://admin.google.com) and create `identity.admins` group. Then add your account to this group. Note: This account has to be also G Suite administrator.
1. Open URL http://localhost:8181 and sign in using account with G Suite admin access. Check if domain and username is correct and paste service account JSON obtained from Google cloud console then click Setup button.

### Application test

Open in browser [http://localhost:8181](http://localhost:8181/) and click *Sign in*.
