# Committing openEHR data

All data commited to an openEHR CDR is done so via a POST /composition call - as a JSON or XML 'blob'. 

As it is committed, the data will be validated against both the appropriate openEHR template and the underlying Reference model schema.

If the data is valid, it will be stored in the CDR and is allocated a unique ID, which is returned by the POST /composition call

This section will submit an example Composition to the CDR by running a `POST / composition` call.

A number of data serialisation options, can be used. In this case we will use the Better `STRUCTURED JSON` format, as it is somewhat easier to use than the current openEHR `CANONICAL JSON` format.

!!! note
Note that this first example uses the Better `Better Ehrscape API` which has a slightly different base URL and parameters than the `openEHR REST API`,though the data is stored identically and can be accseesed from both end points.

#### Ehrscape POST /composition example

##### Parameters

`ehrId`: 

This is is the internal CDR identifier for a specific patient. When a patient is registered with the CDR,an EHR object is created with a unique `ehr_id` identifier, and is associated with an external `subjectId` and subjectNamespace e.g an NHS Number, CHI number, or a local hospital number.

Generally when you first open a patient record session, you will retrieve their `ehrId` via their `subjectID` and `subjectNamespace`. We will explain how to do that in the next section.

For testing purposes, you should use a known `ehrId`. If you have a Postman environment file, an example will be in there, otherwise you can find out how to identify valid ehrIds [here]()


`templateId`: 

This is the identifier of the openEHR template, against which you need to validate the composition. Use `DHI - Urology_PROMs-v0` for this example.  


`format`: 

This defines the format of JSON or XML that you are sending. Use `STRUCTURED` for this example.




## A. Commit an openEHR Composition (`STRUCTURED JSON`)

=== "cURL"
  
  ```bash
      curl 
      --location 
      --request POST '{{ehrscapeBaseUrl}}/composition?ehrId={{ehrId}}&templateId={{templateId}}&committerName=handi&format=STRUCTURED' \
      --header 'Content-Type: application/json' \
      --header 'Authorization: {{basic_auth}}' \
      --data-raw '{
      "prostate_cancer_proms_report": {
          "language": [
              {
                  "|code": "en",
                  "|terminology": "ISO_639-1"
              }
          ],
          "territory": [
              {
                  "|code": "EN",
                  "|terminology": "ISO_3166-1"
              }
          ],
          "context": [
              {
                  "xds_metadata": [
                      {
                          "document_type": [
                              "Patient recorded outcome measures"
                          ]
                      }
                  ],
                  "start_time": [
                      "2020-07-05T13:32:56.186Z"
                  ],
                  "setting": [
                      {
                          "|code": "238",
                          "|value": "other care",
                          "|terminology": "openehr"
                      }
                  ]
              }
          ],
          "howru_score": [
              {
                  "pain_or_discomfort": [
                      {
                          "|code": "at0040",
                          "|value": "none",
                          "|ordinal": 0
                      }
                  ],
                  "feeling_low_or_worried": [
                      {
                          "|code": "at0041",
                          "|value": "slight",
                          "|ordinal": 1
                      }
                  ],
                  "limited_in_what_i_can_do": [
                      {
                          "|code": "at0041",
                          "|value": "slight",
                          "|ordinal": 1
                      }
                  ],
                  "dependent_on_others": [
                      {
                          "|code": "at0043",
                          "|value": "extreme",
                          "|ordinal": 3
                      }
                  ],
                  "summary_score": [
                      6
                  ],
                  "time": [
                      "2020-07-05T13:32:56.186Z"
                  ],
                  "language": [
                      {
                          "|code": "en",
                          "|terminology": "ISO_639-1"
                      }
                  ],
                  "encoding": [
                      {
                          "|code": "UTF-8",
                          "|terminology": "IANA_character-sets"
                      }
                  ]
              }
          ],
          "i-pss_prostate_score": [
              {
                  "a1._incomplete_emptying": [
                      {
                          "|code": "at0015",
                          "|value": "Less Than 1 Time In 5",
                          "|ordinal": 1
                      }
                  ],
                  "a2._frequency": [
                      {
                          "|code": "at0016",
                          "|value": "Less Than Half The Time",
                          "|ordinal": 2
                      }
                  ],
                  "a3._intermittency": [
                      {
                          "|code": "at0017",
                          "|value": "About Half The Time",
                          "|ordinal": 3
                      }
                  ],
                  "a4._urgency": [
                      {
                          "|code": "at0017",
                          "|value": "About Half The Time",
                          "|ordinal": 3
                      }
                  ],
                  "a5._weak_stream": [
                      {
                          "|code": "at0016",
                          "|value": "Less Than Half The Time",
                          "|ordinal": 2
                      }
                  ],
                  "a6._straining": [
                      {
                          "|code": "at0018",
                          "|value": "More Than Half The Time",
                          "|ordinal": 4
                      }
                  ],
                  "a7._nocturia": [
                      {
                          "|code": "at0060",
                          "|value": "3 times",
                          "|ordinal": 3
                      }
                  ],
                  "total_i-pss_score": [
                      18
                  ],
                  "i-pss_score_grade": [
                      {
                          "|code": "at0087",
                          "|value": "8-19 Moderate",
                          "|terminology": "local"
                      }
                  ],
                  "time": [
                      "2020-07-05T13:32:56.186Z"
                  ],
                  "language": [
                      {
                          "|code": "en",
                          "|terminology": "ISO_639-1"
                      }
                  ],
                  "encoding": [
                      {
                          "|code": "UTF-8",
                          "|terminology": "IANA_character-sets"
                      }
                  ]
              }
          ],
          "category": [
              {
                  "|code": "433",
                  "|value": "event",
                  "|terminology": "openehr"
              }
          ],
          "composer": [
              {
                  "|name": "John Smith"
              }
          ]
      }
  }'
  ```


=== "NodeJS + Axios"
  ```js

    var axios = require('axios');

    var data = JSON.stringify({"prostate_cancer_proms_report":{"_uid":["b48780f0-56bb-471a-9b41-9c7077fa6415::a81f47c6-a757-4e34-b644-3ccc62b4a01c::1"],"language":[{"|code":"en","|terminology":"ISO_639-1"}],"territory":[{"|code":"EN","|terminology":"ISO_3166-1"}],"context":[{"xds_metadata":[{"document_type":["Patient recorded outcome measures"]}],"start_time":["2020-07-05T13:32:56.186Z"],"setting":[{"|code":"238","|value":"other care","|terminology":"openehr"}]}],"howru_score":[{"pain_or_discomfort":[{"|code":"at0040","|value":"none","|ordinal":0}],"feeling_low_or_worried":[{"|code":"at0041","|value":"slight","|ordinal":1}],"limited_in_what_i_can_do":[{"|code":"at0041","|value":"slight","|ordinal":1}],"dependent_on_others":[{"|code":"at0043","|value":"extreme","|ordinal":3}],"summary_score":[6],"time":["2020-07-05T13:32:56.186Z"],"language":[{"|code":"en","|terminology":"ISO_639-1"}],"encoding":[{"|code":"UTF-8","|terminology":"IANA_character-sets"}]}],"i-pss_prostate_score":[{"a1._incomplete_emptying":[{"|code":"at0015","|value":"Less Than 1 Time In 5","|ordinal":1}],"a2._frequency":[{"|code":"at0016","|value":"Less Than Half The Time","|ordinal":2}],"a3._intermittency":[{"|code":"at0017","|value":"About Half The Time","|ordinal":3}],"a4._urgency":[{"|code":"at0017","|value":"About Half The Time","|ordinal":3}],"a5._weak_stream":[{"|code":"at0016","|value":"Less Than Half The Time","|ordinal":2}],"a6._straining":[{"|code":"at0018","|value":"More Than Half The Time","|ordinal":4}],"a7._nocturia":[{"|code":"at0060","|value":"3 times","|ordinal":3}],"total_i-pss_score":[18],"i-pss_score_grade":[{"|code":"at0087","|value":"8-19 Moderate","|terminology":"local"}],"time":["2020-07-05T13:32:56.186Z"],"language":[{"|code":"en","|terminology":"ISO_639-1"}],"encoding":[{"|code":"UTF-8","|terminology":"IANA_character-sets"}]}],"category":[{"|code":"433","|value":"event","|terminology":"openehr"}],"composer":[{"|name":"John Smith"}]}});

    var config = {
      method: 'post',
      url: '{{ehrscapeBaseUrl}}/composition?ehrId={{ehrId}}&templateId={{templateId}}&committerName=handi&format=STRUCTURED',
      headers: { 
        'Content-Type': 'application/json', 
        'Authorization': '{{baisc_auth}}}'
      },
      data : data
    };

    axios(config)
    .then(function (response) {
      console.log(JSON.stringify(response.data));
    })
    .catch(function (error) {
      console.log(error);
    });

```

=== "Python + requests"
  ```python 
    
    import requests

    url = "{{ehrscapeBaseUrl}}/composition?ehrId={{ehrId}}&templateId={{templateId}}&format=STRUCTURED"

    payload = "{\n    \"prostate_cancer_proms_report\": {\n        \"_uid\": [\n            \"b48780f0-56bb-471a-9b41-9c7077fa6415::a81f47c6-a757-4e34-b644-3ccc62b4a01c::1\"\n        ],\n        \"language\": [\n            {\n                \"|code\": \"en\",\n                \"|terminology\": \"ISO_639-1\"\n            }\n        ],\n        \"territory\": [\n            {\n                \"|code\": \"EN\",\n                \"|terminology\": \"ISO_3166-1\"\n            }\n        ],\n        \"context\": [\n            {\n                \"xds_metadata\": [\n                    {\n                        \"document_type\": [\n                            \"Patient recorded outcome measures\"\n                        ]\n                    }\n                ],\n                \"start_time\": [\n                    \"2020-07-05T13:32:56.186Z\"\n                ],\n                \"setting\": [\n                    {\n                        \"|code\": \"238\",\n                        \"|value\": \"other care\",\n                        \"|terminology\": \"openehr\"\n                    }\n                ]\n            }\n        ],\n        \"howru_score\": [\n            {\n                \"pain_or_discomfort\": [\n                    {\n                        \"|code\": \"at0040\",\n                        \"|value\": \"none\",\n                        \"|ordinal\": 0\n                    }\n                ],\n                \"feeling_low_or_worried\": [\n                    {\n                        \"|code\": \"at0041\",\n                        \"|value\": \"slight\",\n                        \"|ordinal\": 1\n                    }\n                ],\n                \"limited_in_what_i_can_do\": [\n                    {\n                        \"|code\": \"at0041\",\n                        \"|value\": \"slight\",\n                        \"|ordinal\": 1\n                    }\n                ],\n                \"dependent_on_others\": [\n                    {\n                        \"|code\": \"at0043\",\n                        \"|value\": \"extreme\",\n                        \"|ordinal\": 3\n                    }\n                ],\n                \"summary_score\": [\n                    6\n                ],\n                \"time\": [\n                    \"2020-07-05T13:32:56.186Z\"\n                ],\n                \"language\": [\n                    {\n                        \"|code\": \"en\",\n                        \"|terminology\": \"ISO_639-1\"\n                    }\n                ],\n                \"encoding\": [\n                    {\n                        \"|code\": \"UTF-8\",\n                        \"|terminology\": \"IANA_character-sets\"\n                    }\n                ]\n            }\n        ],\n        \"i-pss_prostate_score\": [\n            {\n                \"a1._incomplete_emptying\": [\n                    {\n                        \"|code\": \"at0015\",\n                        \"|value\": \"Less Than 1 Time In 5\",\n                        \"|ordinal\": 1\n                    }\n                ],\n                \"a2._frequency\": [\n                    {\n                        \"|code\": \"at0016\",\n                        \"|value\": \"Less Than Half The Time\",\n                        \"|ordinal\": 2\n                    }\n                ],\n                \"a3._intermittency\": [\n                    {\n                        \"|code\": \"at0017\",\n                        \"|value\": \"About Half The Time\",\n                        \"|ordinal\": 3\n                    }\n                ],\n                \"a4._urgency\": [\n                    {\n                        \"|code\": \"at0017\",\n                        \"|value\": \"About Half The Time\",\n                        \"|ordinal\": 3\n                    }\n                ],\n                \"a5._weak_stream\": [\n                    {\n                        \"|code\": \"at0016\",\n                        \"|value\": \"Less Than Half The Time\",\n                        \"|ordinal\": 2\n                    }\n                ],\n                \"a6._straining\": [\n                    {\n                        \"|code\": \"at0018\",\n                        \"|value\": \"More Than Half The Time\",\n                        \"|ordinal\": 4\n                    }\n                ],\n                \"a7._nocturia\": [\n                    {\n                        \"|code\": \"at0060\",\n                        \"|value\": \"3 times\",\n                        \"|ordinal\": 3\n                    }\n                ],\n                \"total_i-pss_score\": [\n                    18\n                ],\n                \"i-pss_score_grade\": [\n                    {\n                        \"|code\": \"at0087\",\n                        \"|value\": \"8-19 Moderate\",\n                        \"|terminology\": \"local\"\n                    }\n                ],\n                \"time\": [\n                    \"2020-07-05T13:32:56.186Z\"\n                ],\n                \"language\": [\n                    {\n                        \"|code\": \"en\",\n                        \"|terminology\": \"ISO_639-1\"\n                    }\n                ],\n                \"encoding\": [\n                    {\n                        \"|code\": \"UTF-8\",\n                        \"|terminology\": \"IANA_character-sets\"\n                    }\n                ]\n            }\n        ],\n        \"category\": [\n            {\n                \"|code\": \"433\",\n                \"|value\": \"event\",\n                \"|terminology\": \"openehr\"\n            }\n        ],\n        \"composer\": [\n            {\n                \"|name\": \"John Smith\"\n            }\n        ]\n    }\n}"
    headers = {
    'Content-Type': 'application/json',
    'Authorization': 'Basic e3tVc2VybmFtZX19Ont7UGFzc3dvcmR9fQ=='
    }

    response = requests.request("POST", url, headers=headers, data = payload)

    print(response.text.encode('utf8'))

  ```



### Response for POST /composition

```json
{
    "meta": {
        "href": "https://cdr.code4health.org/rest/v1/composition/59e8f5a2-6fb6-47d5-9acd-ae6309d0f1dd::a81f47c6-a757-4e34-b644-3ccc62b4a01c::1"
    },
    "action": "CREATE",
    "compositionUid": "59e8f5a2-6fb6-47d5-9acd-ae6309d0f1dd::a81f47c6-a757-4e34-b644-3ccc62b4a01c::1"
}
```





