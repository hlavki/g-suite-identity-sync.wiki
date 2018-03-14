Installation is pretty simple. Best and recommended way to run application is via docker compose. There are several docker-compose.yml templates for various scenarios. Anyway, there are [some steps](GSuite-configuration), that need to be done on GSuite site, before you start installation.

## Start application

Make sure you have installed [**docker**](https://docs.docker.com/engine/installation/) and [**docker compose**](https://docs.docker.com/compose/install/).

1. Download [docker-compose.yml](https://raw.githubusercontent.com/hlavki/gsuite-identity-sync/master/docker-compose.yml) for latest release.
1. Rename downloaded p12 file to `service-account.p12` and move it to same directory as docker-compose.yml
1. Edit docker-compose.yml and set LDAP configuration based on your preferences in both services
1. Run `docker-compose up -d` and follow logs with `docker-compose logs -f`

#### Configuration

1. Copy private key to configuration `docker cp ./service-account.p12 accountmanager_identity_1:/opt/karaf/etc/keystore/`
1. Run command `ssh karaf@localhost -p 8101` or use putty (password is `karaf`). Karaf console will open.
1. To list all configuration properties run `config:list "(service.pid=eu.hlavki.identity*)"`
1. Run karaf commands to set private key location and password configuration:

for 0.2.x version:
```
config:edit eu.hlavki.identity
config:property-set oauth2.serviceAccount.privateKey.passphrase notasecret
config:property-set oauth2.serviceAccount.privateKey.file /opt/karaf/etc/keystore/service-account.p12
config:update
```
for 0.3.x version:
```
config:edit eu.hlavki.identity.google
config:property-set oauth2.serviceAccount.privateKey.passphrase notasecret
config:property-set oauth2.serviceAccount.privateKey.file /opt/karaf/etc/keystore/service-account.p12
config:update
```

### Application test

Open in browser [https://localhost:8443/](https://localhost:8443/) and click *Sign in*.
