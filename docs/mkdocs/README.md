# Overview

{{ macros_info() }}

This set of documentation will introduce you to some of the principles behind openEHR and how to start working with the APIs and data formats that the various openEHR CDRs (Clinical Data Repositories) support.

#### Postman 

We strongly recommend that you orientate yourselves using the free Postman tool, as this will let you easily play with the various API calls without writing any code. Once you understand the principles it will be much easier to write code for your own environment, and better still, Postman can often generate code examples in a varierty of languages.

To make life easier, we have prepared a `Postman collection` which is essentially a pre-cooked set of openEHR API calls, for which when used with Postman environment files, can be used to point very quickly at an endpoint and get playing.

Click the 'Run Postman Button' to import the Postman 'Apperta C4H openEHR REST APIs' collection and the associated 'dhi-scotland' environment..

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/eb1056a44f7c2fe3ddfb#?env%5Bdhi-scotland%5D=W3sia2V5IjoiZWhyc2NhcGVCYXNlVXJsIiwidmFsdWUiOiIiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6Im9wZW5laHJCYXNlVXJsIiwidmFsdWUiOiIiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6Im9wZW5FaHJFeHBsb3JlciIsInZhbHVlIjoiaHR0cHM6Ly9leHBsb3Jlci5jb2RlNGhlYWx0aC5vcmcvZXhwbG9yZXIiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6IkNEUk5hbWUiLCJ2YWx1ZSI6ImVocnNjYXBlLmNvbSIsImVuYWJsZWQiOnRydWV9LHsia2V5IjoiZG9tYWluU3VmZml4IiwidmFsdWUiOiJjb2RlNGhlYWx0aC5vcmciLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6IlNlc3Npb25IZWFkZXIiLCJ2YWx1ZSI6IkVoci1TZXNzaW9uLWRpc2FibGVkIiwiZW5hYmxlZCI6dHJ1ZX0seyJrZXkiOiJVc2VybmFtZSIsInZhbHVlIjoiYTgxZjQ3YzYtYTc1Ny00ZTM0LWI2NDQtM2NjYzYyYjRhMDFjIiwiZW5hYmxlZCI6dHJ1ZX0seyJrZXkiOiJQYXNzd29yZCIsInZhbHVlIjoiJDJhJDEwJDYxOWtpIiwiZW5hYmxlZCI6dHJ1ZX0seyJrZXkiOiJBdXRob3JpemF0aW9uIiwidmFsdWUiOiJCYXNpYyBZVGd4WmpRM1l6WXRZVGMxTnkwMFpUTTBMV0kyTkRRdE0yTmpZell5WWpSaE1ERmpPaVF5WVNReE1DUTJNVGxyYVE9PSIsImVuYWJsZWQiOnRydWV9LHsia2V5IjoiYWNjb3VudE5hbWUiLCJ2YWx1ZSI6ImRoaS1zY290bGFuZCIsImVuYWJsZWQiOnRydWV9LHsia2V5IjoiY29tbWl0dGVyTmFtZSIsInZhbHVlIjoiRHIgQ2hhbCIsImVuYWJsZWQiOnRydWV9LHsia2V5IjoicGF0aWVudE5hbWUiLCJ2YWx1ZSI6Ikl2b3IgQ294IiwiZW5hYmxlZCI6dHJ1ZX0seyJrZXkiOiJzdWJqZWN0SWQiLCJ2YWx1ZSI6Ijk5OTk5OTkwMDAiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6Im5oc051bWJlciIsInZhbHVlIjoiOTk5OTk5OTAwMCIsImVuYWJsZWQiOnRydWV9LHsia2V5Ijoic3ViamVjdE5hbWVzcGFjZSIsInZhbHVlIjoidWsubmhzLm5oc19udW1iZXIiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImVocklkIiwidmFsdWUiOiIzZTY3NDczOS05NTBjLTRiOGEtOTc2Yi01YWVmMjFjNjE4YzUiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6InBhcnR5SWQiLCJ2YWx1ZSI6IjQwOTUwMyIsImVuYWJsZWQiOnRydWV9LHsia2V5IjoidGVtcGxhdGVJZCIsInZhbHVlIjoiREhJIC0gVlRFIEFzc2Vzc21lbnQtdjAiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImNvbXBvc2l0aW9uSWQiLCJ2YWx1ZSI6IjA5NWFkYzg3LTcxY2MtNDFlMS1hYTQ2LWFmOWQ3MmY4ZGRmNjo6YTgxZjQ3YzYtYTc1Ny00ZTM0LWI2NDQtM2NjYzYyYjRhMDFjOjoxIiwiZW5hYmxlZCI6dHJ1ZX1d)

Documentation for the Postman collection is [here](https://documenter.getpostman.com/view/20729/T1DiGLmn)

![](images/readme-postman-docs.png)

### Which API to use?

For more information on the various APIs  see [Overview of the different CDR APIs](intro/INT2-overview-rest-apis.md).

To get started we suggest you focus on the Better Ehrscape API. Although this is proprietary to Better and will soon be supplanted by the openEHR REST API, it uses some simplified data formats that can make life much easier. These formats are being adopted by the wider CDR community as part of the openEHR CDR API, so this advice will change, once this is better established.

In other respects the Better API is conceptually very simialr and you will not find it hard to adjust to the openEHR REST API, indeed one possibility is to use the standard API for most calls.


### Key content

[Getting started with Postman and the openEHR REST collection](postman/PM1-postman-getting-ready.md)

[Introduction to openEHR](intro/INT1-overview-openehr.md)

[Overview of the different CDR APIs](intro/INT2-overview-rest-apis.md)

[Working with the Better Ehrscape API](cdr/ehrscape/ECDR1-authentication.md)

[Working with the openEHR REST API](cdr/openehr/OCDR1-authentication.md)




