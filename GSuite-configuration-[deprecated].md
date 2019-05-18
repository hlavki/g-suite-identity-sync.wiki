**Deprecated. Use [GSuite configuration](GSuite-configuration) page for current version**

## GSuite preparation

### Create project

1. Open [Developer console](https://console.cloud.google.com/cloud-resource-manager)
1. Click on **Create Project**, type **Project Name** value *Account Manager* and click *s *Create**
1. Wait for project creation
1. Select created project

### Allow API

1. Open APIs & Services -> [Library](https://console.cloud.google.com/apis/library)
1. Make sure *Account Manager* project is selected.
1. Search for *Google People API* and then click to **Enable**
1. Repeat previous step with *Admin SDK*

### Create OAuth Consent Screen

1. Open APIs & Services -> Credentials -> [OAuth consent screen](https://console.cloud.google.com/apis/credentials/consent)
1. Setup e-mail
1. Project name: *"Account Manager"*
1. Click **Save**

### Create authorization credentials for Web Application

1. According to the instructions [1](https://developers.google.com/identity/protocols/OAuth2WebServer#creatingcred) or [2](https://developers.google.com/identity/sign-in/web/server-side-flow#step_1_create_a_client_id_and_client_secret) create Web Application credentials
1. Write e.g. *"Account manager client"* into *Name*
1. Field *Authorized JavaScript origins* leave empty
1. Field *Authorized redirect URIs* fill with
    - `http://localhost:8181/cxf/oidc/rp/complete`
1. Click **Create** and save client ID and client secret.

### Craete Service account and permissions

1. According to the [instructions](https://developers.google.com/identity/protocols/OAuth2ServiceAccount#creatinganaccount) create Service Account
1. Write e.g. *GSuite services client* into *Name*
1. Check *Furnish a new private key* and choose **p12** for private key format
1. Check *Enable G Suite Domain-wide Delegation*
1. Click **Create** and save p12 file and private key password
1. Open [GSuite Admin Console](https://admin.google.com)
1. Check **Security -> API Reference -> Enable API access**
1. According to the [instructions](https://developers.google.com/identity/protocols/OAuth2ServiceAccount#delegatingauthority) delegate these permissions
    - `https://www.googleapis.com/auth/admin.directory.group.readonly` - Scope for only retrieving group, group alias, and member information.
    - `https://www.googleapis.com/auth/admin.directory.user` - Global scope for access to all user and user alias operations. (Don't need if you don't want to synchronize password to GSuite)

