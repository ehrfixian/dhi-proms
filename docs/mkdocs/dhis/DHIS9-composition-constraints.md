# Understanding composition Constraints and validation

![](../images/dhi-proms-app-example.png)

As it is committed, the data will be validated against both the appropriate openEHR template and the underlying Reference Model schema.

If the data is valid, it will be stored in the CDR and is allocated a unique `compositionID`, which is returned by the POST /composition call on a successful call.

One of the key challenges in working with openEHR, is in understanding the complexities of the various datatypes and the other validation rules that apply for any particular template.

The constraint and validation rules are applied in by

1. The Reference model

2. Archetype-level constraints

3. Template-level constraints


How to figure out which constraints apply?

As an example, I know that a particular coded entry list (perhaps drop-down) allows only a fixed selection of possible answers, which are probably coded ( a good example being a PROMS score). Where can I find how these are defined?

The ultimate source of truth is the `.opt` 'Operational template' which is uploaded to the CDR. It is essentially an aggregation of all the archetype constraints, and any local template constraints, which are than applied ot the underlying RM to give the full validation target.

The .opt is a faithful representation of the underlying in-memory objects but is a pretty difficult beast to parse and understand.

Fortunately Better provide a 'web template' utility which generates a JSON version of the validation statement but in a much more understandable format -both for human consumption and parsing. The web template facility is available both from the Ehrscape API, and as an export option from the openEHR Archetype Designer. We understand that ehrBase are developing a similar export facility and we expect this to become part of the openEHR standard in due course.

#### Better Ehrscape: `GET /template - Retrieve a web template'

##### Parameters

**`templateId`**:  
This is the identifier of the openEHR template, against which you need to validate the composition, in this case `DHI - Urology_PROMs-v0`  

**`format`**:  
This defines the format of JSON or XML that you are sending. Use `STRUCTURED` for this example.

    
##### Request

=== "Postman"
    ![](../images/dhi-web-template-postman.png)

=== "cURL" 
    ```bash

        curl --location \
        --request GET '{{cdr.ehrscapeBaseUrl}}/template/DHI - Urology_PROMs-v0' \
        --header 'Authorization: {{cdr.authToken}}' \
    ```
=== "NodeJS/Axios"
    ```js
        var axios = require('axios');

        var config = {
         method: 'get',
         url: '{{cdr.ehrscapeBaseUrl}}/template',
        headers: { 
            'Content-Type': 'application/json', 
            'Authorization': '{{cdr.authToken}}', 
    
                };

        axios(config)
        .then(function (response) {
        console.log(JSON.stringify(response.data));
        })
        .catch(function (error) {
        console.log(error);
        });

    ```
=== "Python/requests"
        ```python
        import requests

        url = "{{cdr.ehrscapeBaseUrl}}/template"
   
        headers = {
        'Content-Type': 'application/json',
        'Authorization': '{{cdr.authToken}}',
        }

        response = requests.request("GET", url, headers=headers)

        print(response.text.encode('utf8'))
    ```

##### Response
```json
{
    "meta": {
        "href": "{{cdr.ehrscapeBaseUrl}}/v1/composition/59e8f5a2-6fb6-47d5-9acd-ae6309d0f1dd::a81f47c6-a757-4e34-b644-3ccc62b4a01c::1"
    },
    "action": "CREATE",
    "compositionUid": "59e8f5a2-6fb6-47d5-9acd-ae6309d0f1dd::a81f47c6-a757-4e34-b644-3ccc62b4a01c::1"
}
```

A successful commit will give a `200` response code. 

If the JSON is incorrectly formatted or there is a data validation error, you will get an error message. Interpreting validation error messages can be quite challenging for those new to openEHR, so we will cover this in a separate section later.

!!! tip "The `Composition Id` and versioning"

    The `compositionId` (sometimes `uid` or `compositionUid`) is the unique identifier allocated to (and held within) every composition stored within the CDR.

    You will see that it ends in `...::1`. The `1` is the version of this composition instance. If you need to update the instance (perhaps because of an error), you need to do so via a PUT / composition call and if successful the composition version number will clock up to `::2`.

    In essence every commit is versioned and retained for medico-legal reasons.

    **Initial version**  
    `2cf04d6c-31e8-4599-a14b-9a0add4de5d9::fivium.ehrscape.com::1`

    **Revised version**  
    `2cf04d6c-31e8-4599-a14b-9a0add4de5d9::fivium.ehrscape.com::2`

    If you need to retrieve a composition, it is normally ok to simply use
    the root part `2cf04d6c-31e8-4599-a14b-9a0add4de5d9` which will return
    the latest revision in the current repository.

    Similarly, when a composition is deleted, this is a *logical delete* and the composition can always be retrieved, though is not normally accessible via querying.

We will go through the process of [updating a composition](DHIS8-updating-proms-data.md), via a `PUT /composition` call later.

For now let's just [retrieve the composition](DHIS7-retrieving-proms-data.md) we just committed, via the `GET /composition` call.




