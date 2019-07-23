# Overview

To enable Adobe Stock licensing functionality, the end user must sign into Adobe. The method of authentication used will be Adobe's implementation of [OAuth 2.0](https://www.adobe.io/authentication/auth-methods.html#!AdobeDocs/adobeio-auth/master/OAuth/OAuth.md).

The key features of the Adobe OAuth workflow are:

- End user is redirected to the Adobe website to sign in by the host application. All login functions at Adobe are managed by Adobe IMS (Identity Management Services).
- User either signs in with existing login, or creates a new Adobe ID (this is free).
- The first time signing in, the user grants permission to the host application to access the user's identity and profile.
- After a successful login, the user is redirected back to the host application along with a temporary authorization code.
- At this point, the host app will POST the authorization code to Adobe IMS, and receive back an access token and a refresh token.
- The host app will send the user's access token with any request to the Stock License API.
- When the access token expires after 24 hours, the host app can automatically request a new access token by sending the refresh token. The refresh token is by default valid for 14 days.
- The user should be able to sign out from the host app, in which case the app will logout the user. In addition, the user should be able to revoke permission from the app on the Adobe.com website by logging into their profile.

# Resources

The Adobe OAuth workflow is essentially the same for all Adobe products and services, however Adobe Stock has created some additional materials and resources specific to Stock.

- [Overview of OAuth 2.0 at Adobe](https://www.adobe.io/authentication/auth-methods.html#!AdobeDocs/adobeio-auth/master/OAuth/OAuth.md)
- [Stock OAuth workflow guide](https://github.com/adobe/stock-api-docs/blob/master/supplemental/Stock-Authorization-Code-Workflow.pdf)
- [Stock sample OAuth code for PHP](https://bitbucket.org/chfabbro/authcode-php/src/master/)

If you have follow-up questions, please post to the [#adobe-stock](https://magentocommeng.slack.com/messages/CJLSYEPFA) public channel on Slack, and/or email [stockapis@adobe.com](mailto:stockapis@adobe.com?subject=%5BMagento%20integration%5D%20Stock%20API%20question).