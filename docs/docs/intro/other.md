Two forms of persistence/versioning strategy can be employed

1.  **‘Event document’ strategy**

    Most compositions will be saved as ‘events’. Each instance of the
    event creates an entirely new composition with a new unique
    identifier. This equates to a POST in Restful terms. Examples would
    be a GP encounter, Nursing observation or Discharge report. Updated
    versions of these kinds of documents would only be created if an
    error or inaccuracy needed to be corrected.

2.  **‘Curated document’ strategy**

    A less common, but important versioning strategy involves ‘curated
    documents’ where it is important to hold a single instance of a
    named document, but which requires to be continually updated as a
    ‘source-of-truth’. Examples might be a Problem summary, a list of
    known allergies, or an End-of-Life Care Plan. The common factor with
    these type of documents is that there should only ever be a single
    instance which reflects the current known facts or understanding. Of
    course previous versions must remain accessible for medico-legal
    purposes.


#  Ehrscape domains and EhrExplorer

The [Operon Ehrscape](https://test.operon.systems) openEHR service
provided by [Marand](http:/marand.si) is configured to allow app
developers to setup and work their own individual `domain`, populated
with its own dummy patient data and openEHR content models and allows
both read and write access to the data and for the upload of new openEHR
content models.

Each Ehrscape domain has its own login and password and in the near
future may also be accessed via an Ouath2 session from trusted provider.

There are 2 methods of accessing the ehrscape API



2.  Create a Basic Authentication string and pass this to each API call.
    This is simpler to work with, particularly where it is not easy to
    maintain a session variable e.g. in an API testing tool like Postman
    but incurs an overhead of having to resolve the username and
    password for each call.

## Requesting an Ehrscape domain

You can request an Ehrscape Domain via the Operon website. You will need
to be a registered Operon user and access to your Ehrscape domain will
require your Operon login and password. You will also need to provide a
simple, unique `domain name` such as `freshehr` or `cerner`. This will
be used to create a unique internal server name such as
`ehrscape.operon.ehrscape` used internally by Ehrscape.

An example of an ehrscape Domain that is being used for C4H Training
might be

    login: operon_training
    password: 223ergt$
    domain_name: ehrscape.c4h.training

### baseURL

The baseURL for all Operon Ehrscape API calls is
<https://test.operon.systems/rest/v1>.


## EhrExplorer

![EHR Explorer](/images/ehr_explorer.png)

The Marand EhrExplorer tool can be used to create openEHR queries and to
visualise the openEHR content models being used by your domain

1.  Browse to [EHRExplorer](https://test.operon.systems/explorer/)

2.  Enter the name and password for your C4H Ehrscape domain as above

3.  Leave the domain field as `ehrscape`

In the navigation bar on the left you can double-click on the `Vital signs encounter` template, which will open the template in the
bottom-right panel. Right-click on nodes for further details of the
constraints applied.

e.g. If you navigate to **'\$\$\$'** and right-click you can examine the
internal _'atcode'_ constraints allowed for this element.

## Ehrscape API browser

1.  Browse to [EHRScape API
    Explorer](https://test.operon.systems/api-explorer.html)

2.  Press the ![Tool button](/images/tool_button.png) tool setting
    button and set userName to `c4h_train` and password to `c4h_train99`

3.  Any test calls in the API browser will now work against the Operon
    Training domain.

## Using Postman to test API calls

The [Postman add-on](http://getpostman.com) is vey useful for testing
API calls outside of an application context. [Postman collection and
environment files](/technical/postman) are available for the C4H. The
collection file contains all of the relevant Ehrscape API calls and a
Postman Environment file matching your domain details will be created
and which you may import.


## Domain provisioning

When your domain is setup you will be provided with the following

1.  Access to a personal domain on Operon Ehrscape with login, password
    and domain name.

2.  Access to the Ehrscape EhrExplorer tool.

3.  Acess to the Ehrscape ApiExlorer tool.

4.  The domain will be populated with

    - Several dummy patents

    - openEHR content models and dummy data for

    - Nursing Vital signs encounter.
