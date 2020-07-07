Getting started

Let's get started by hooking up to an openEHR CDR via the openEHR REST API. This API sis supported by a number of openEHR vendors. We have inlcded examples for the Highmed/Vitasystems ehrBase CDR and the Better CDR availalable via the Apperta Code4Health platform.

Authentication

All off the REST API calls require some sort of authnetication in the header. In production this is liklely to be something like JSON Web Tokens (JWT) bur for demo pruprses both ehrBase and betterCDR support 'Basic Auth' based on a Username and password.


Basic Authentication

If you have a Postman enviromment file related to your CDR, you should be able to find the Username and password, and possibly the Basic Auth token, pre-calculated.

If it is not pre-calculated, it is easy to do so with code like this Typescript.

```typescript
```

You then need to send that token in the Authorization header of your REST call.


Connecting to the CDR

To test our basic connection to the CDR, we will perform a very simple 'List templates' call to list the openEHR templates currently registered with the CDR.

