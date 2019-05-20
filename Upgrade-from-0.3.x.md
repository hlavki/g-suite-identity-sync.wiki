Since version 0.4.x and above has new configuration UI, there are some incompatibilities with previous version.
You have to do these steps:

1. Just for sure, backup your previous configuration
1. Stop and remove old container:
   ```bash
   docker-compose stop identity
   docker-compose rm identity
   ```
1. Find and remove `identity-config` volume:
   **Don't remove LDAP volumes!!!**
   ```bash
   docker volume ls
      DRIVER              VOLUME NAME
      local               hlavki_identity-config
      local               hlavki_ldap-config
      local               hlavki_ldap-data
   ```
   ```
   docker volume rm hlavki_identity-config
   ```
1. Remove `GSUITE_SERVICE_ACCOUNT_EMAIL` and `GSUITE_SERVICE_ACCOUNT_SUBJECT` environment properties from `docker-compose.yml`
1. Upgrade image version in `docker-compose.yml` to `hlavki/g-suite-identity-sync:0.4.0`
1. Go to [Service accounts page](https://console.cloud.google.com/iam-admin/serviceaccounts) and open previously used service account, clik `Edit` then `Create key` with JSON type. Save JSON file.
1. Go to G Suite [Admin groups page](https://admin.google.com/ac/groups) and create group `identity.admins` and add your admin account.
1. Go to [API Client Access](https://admin.google.com/AdminHome?chromeless=1#OGX:ManageOauthClients) page and overwrite scopes for existing ClientId with value: `https://www.googleapis.com/auth/admin.directory.group.readonly,https://www.googleapis.com/auth/admin.directory.user,https://www.googleapis.com/auth/admin.reports.audit.readonly`
1. Run identity server
   ```bash
   docker-compose up -d
   ```
1. Visit [http://localhost:8181](http://localhost:8181), login with admin account, paste service account JSON and click `Setup`.