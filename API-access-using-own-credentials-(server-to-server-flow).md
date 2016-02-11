This guide will walk you through how to setup OAuth2 for API access using your own credentials using [server to server flow](https://developers.google.com/identity/protocols/OAuth2#serviceaccount). These steps only need to be done once, unless you revoke or delete your OAuth2 credentials.

### Step 1 - Creating OAuth2 credentials

Follow the steps for the product you're using to generate a **service account ID and a *.p12 file**, then come back to this page.

> If you're an AdWords user, please note that this flow requires a [Google Apps Domain](https://apps.google.com).

* [AdWords](https://developers.google.com/adwords/api/docs/guides/service-accounts#steps)
* [DFP](https://developers.google.com/doubleclick-publishers/docs/authentication)

### Step 2 - Setting up the client library

Configure the following keys in your `App.config / Web.config`.

```XML
<add key="OAuth2Mode" value="SERVICE_ACCOUNT" />
<add key="OAuth2ServiceAccountEmail" value="INSERT_OAUTH2_SERVICE_ACCOUNT_EMAIL_HERE" />
<add key="OAuth2PrnEmail" value="INSERT_OAUTH2_USER_EMAIL_HERE" />
<add key="OAuth2JwtCertificatePath" value="INSERT_OAUTH2_JWT_CERTIFICATE_PATH_HERE" />
<add key="OAuth2JwtCertificatePassword" value="INSERT_OAUTH2_JWT_CERTIFICATE_PASSWORD_HERE" />
```

Note that the default certificate password is `notasecret`. No additional code is required to configure `AdsUser` in this case.