# Getting started

Let's get started by hooking up to an openEHR CDR via the openEHR REST API. 

This API is supported by a number of openEHR vendors, including Code24, DIPS, Better, Ocean and Vitasystems.

 We have included examples for the ehrBase CDR and the Better CDR used by the Apperta Code4Health platform.

## Authentication

All of the openEHR CDR API calls require some sort of authentication in the header. In production this is likely to be something like `JSON Web Tokens` (JWT) but for demo purposes both ehrBase and betterCDR support `Basic Auth` based on a Username and Password.


### Basic Authentication

If you have a Postman enviromment file related to your CDR, you should be able to find the Username and password, and possibly the Basic Auth token, pre-calculated.

If it is not pre-calculated, it is easy to do so with code like this Typescript.

```js
 const authString = btoa(`${username}:${password}`)
 const authToken = `Basic: ${authString}`
        
```

You then need to send that token in the Authorization header of your REST call e.g. 

```bash
curl --location --request GET 'https://cdr.code4health.org/rest/openehr/v1/definition/template/adl1.4' \
--header 'Accept: application/json' \
--header 'Prefer: return=minimal' \
--header 'Authorization: Basic ZWhyYmFzZS11c2VyOlN1cGVyU2VjcmV0UGFzc3dvcmQ='
```


## Connecting to the CDR


To test our basic connection to the CDR, we will perform a very simple `List templates` call to list the openEHR templates currently registered with the CDR -> [Working with openEHR Templates](CDR%20-%20Working%20with%20openEHR%20templates.md)
