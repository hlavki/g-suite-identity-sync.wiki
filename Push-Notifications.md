From version 0.4.0 of G Suite identity synchronizer you can use push notifications, which means you can be instantly notified about changes in G Suite admin console.

You have to follow these steps to make it work. Let's say this application listen on [https://accounts.company.com](https://accounts.company.com):

1. [Register](https://developers.google.com/admin-sdk/reports/v1/guides/push#registering-your-domain) domain `accounts.company.com`. 
1. Login to G Suite identity synchronizer with admin account, then `Menu` -> `Settings` and check if endpoint is set to `accounts.company.com` and then press `Enable` button. 
1. If everything works you can see in log message like:
```
Init request from Google push notifications!
```