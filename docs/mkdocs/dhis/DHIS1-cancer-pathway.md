# Documentation specific to DHI Scotland Cancer pathway project

This section covers some exmaples that are very speific to the DHI-Scotland Cancer pathways project.

The demonstrator use-cases are ...


1. Access a patient record from an openEHR CDR that simulates the National Digital Platform (NDP-CDR), identify the current ReSPECT form, and query for some limited information for display in the PHR app (Cohesion). Allow a third-party PDS(Mydex) to access this composition, by supplying a suitable access token and the compositionID of the Respect form)

The initial proposed dataset is
- the uid of the ReSPECT composition
- the date last committed and status and author name
- the clinical leads responsible for the form.
- The patient preferences.
- the clinical recommendation, including the specific CPR (resuscitation) decision

The exact details to be discussed with McMillan  but the principles will not change.
  
#### Technical requirements

##### For PHR (Cohesion)

 - Retrieve the patients NDP-CDR `ehrId` from their CHI Number.
 - run an AQL query to find the current ReSPECT form (if it exists) and dispaly the queryed data (as above)
 - Pass an access token and compositionId to PDS, so that PDS can access the composition from NDP-CDR (or perhaps proxied through PHR).

##### For PDS (Mydex)

 - Retrieve the patients NDP `ehrId` from their CHI Number.
 - Retrieve the composition from NDP-CDR (perhaps proxied through PHR).


2. Allow patient to enter some cancer-specific PROMS information via their PHR app (Cohesion) and have it stored in the NDP-CDR. Potentially also display all recent PROMS data (however committed) via a query to the NDP-CDR. Allow third parties (e.g. MyClinicalOutcomes to add and query data in the same way, to demostrate app independence).


#### Technical requirements

##### For PHR (Cohesion)

 - Retrieve the patients NDP-CDR `ehrId` from their CHI Number.
 - run an AQL query to find recent PROMS records and display subset of results (table or graph)
 - Commit a composition to the NDP-CDR via a composition (STRUCTURED format)
 - Retrieve and update that composition



   
