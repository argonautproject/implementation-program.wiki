***
***

# Patient search & read

## Sprint 1 Results
Sprint 1 has formally ended.  A summary is available below.  Participants are welcome to continue testing and reporting results in the [Sprint 1 Spreadsheet](https://docs.google.com/spreadsheets/d/10kczyW4cTStPm1CuRAZVNb9WSgbAAZVoG3DNZuj2uyo/edit#gid=0)

## Sprint 1 Instructions

### What we need from you up front!

#### **Every server shares** in the [Sprint 1 Spreadsheet](https://docs.google.com/spreadsheets/d/10kczyW4cTStPm1CuRAZVNb9WSgbAAZVoG3DNZuj2uyo/edit#gid=0):

 * Organization name and contact
 * FHIR endpoint URL
 * List of FHIR Patient IDs (that is, `Patient.id`, not `Patient.identifier`)
 * Authorization token(s), which are simple fixed values for now (Note: some servers, including Argonaut's reference server, may need to issue different tokens to different clients for policy reasons)

#### **Every client shares** in the [Sprint 1 Spreadsheet](https://docs.google.com/spreadsheets/d/10kczyW4cTStPm1CuRAZVNb9WSgbAAZVoG3DNZuj2uyo/edit#gid=0):


 * Organization name and contact
 * Public demo URL if available

### Overview: FHIR API Calls

Welcome to Argonaut's first implementation sprint!

We'll focus on the basics, beginning with **two FHIR API calls** that every participating server should expose, and every participating client should invoke:

**`GET /Patient/{id}`** Retrieve a patient's basic demographics and identifiers, given a unique patient id. Think of this as the "Hello world" of FHIR.  

And cross-patient demographics search, using a single FHIR API call:

**`GET /Patient?[parameters]`** Find patients based on a variety of demographic criteria.

The following search parameters must be supported at a minimum:
 * `name`
 * `family`
 * `given`
 * `identifier`
 * `gender`
 * `birthdate`

For details, [see here](http://argonautwiki.hl7.org/index.php?title=Patient).

#### Notes

Until publication of FHIR DSTU2 (~September), all **Argonaut Implementation efforts will use the [May 2015 DSTU2 Preview](http://hl7.org/fhir/2015May/index.html)**. We will not track the flurry of (mostly minor) changes leading up to the final publication of DSTU2, to avoid aiming at a moving target.

### Overview: Authorization 

The first Argonaut sprint will focus on getting data services up and running even before a complete authorization flow is implemented. This way we can ensure that all participating servers have correctly exposed FHIR API endpoints before we lock those endpoints down with a full OAuth approval process.

So for this first sprint, each server will publish its FHIR endpoint URL along with an access token that clients can include in an HTTP Authorization header with each API call:

    Authorization: Bearer {server-specific-token-here}

This access token will be in the form of an OAuth bearer token, and will be presented just like an OAuth bearer token, but clients won't go through the OAuth dance to obtain it, and servers won't need to support the OAuth approval dance quite yet.

**This is a first step** toward what we'll tackle in later sprints: a full-on OAuth 2.0 implementation. (Of course,  if you're looking to dive in early to Argonaut's [SMART on FHIR OAuth profile](http://fhir-docs.smarthealthit.org/argonaut-dev/authorization/), we'll be happy to provide support!)


### Success Criteria for Clients

 - [ ] A client developer has published client details (see above) to the [spreadsheet](https://docs.google.com/spreadsheets/d/10kczyW4cTStPm1CuRAZVNb9WSgbAAZVoG3DNZuj2uyo/edit#gid=0).

 - [ ] A client developer has viewed the spreadsheet to obtain configuration details for all servers.

 - [ ] A client is configured to query to a server using a pre-specified authorization token.

 - [ ] A client has connected to a server and fetched patient demographics via `GET /Patient/{id}`.

 - [ ] A client has connected to a server and searched through available Patients via `GET /Patient?[parameters]`.

### Success Criteria for Servers

 - [ ] A server developer has published server details (see above) to the [spreadsheet](https://docs.google.com/spreadsheets/d/10kczyW4cTStPm1CuRAZVNb9WSgbAAZVoG3DNZuj2uyo/edit#gid=0).

 - [ ] A server has exposed valid FHIR Patient resources via `GET /Patient/{id}`. These resources should be valid according to the [DAF Patient profile](http://hl7.org/fhir/2015May/patient-daf.html), which includes extensions for race and ethnicity.

 - [ ] A server has exposed a Patient search endpoint  via `GET /Patient?[parameters]`, supporting at least the following search parameters: `name`,  `family`,  `given`, `identifier`, `gender`, and `birthdate`

 - [ ] A server has ensured that every API request includes a valid Authorization token, supplied via:


          Authorization: Bearer {server-specific-token-here}


 - [ ] A server has rejected any unauthorized requests by returning an HTTP `401 Unauthorized` response code.

### Sprint 1 Summary

####Sprint Results
* Tracked results are available on the [Sprint 1 tracking sheet] (https://docs.google.com/spreadsheets/d/10kczyW4cTStPm1CuRAZVNb9WSgbAAZVoG3DNZuj2uyo/edit#gid=0).  There were 18 servers and 18 clients signed up for the Sprint.  Testing results were reported by 4 clients against 13 servers.  Most testing was successful with a few minor issues reported.  However, as described below, reporting was fairly light and we request that all testers provide more detailed and descriptive reporting for future Sprints.

####Sprint Process
* On the last call it was determined that the original proposal to search for documents as one of the API calls was not appropriate for Sprint 1 and should instead be replaced with a demographic search. Approved FHIR API Calls for Sprint 1 are: Call 1 = get a patient at a single ID. Call 2 = cross patient demographic search. The wiki was updated to reflect the change.

* A recommendation was made for providing more detailed information on servers.  For example, it is helpful for organizations to understand whether the web end point is secured, or unsecured, or both, and for Sprint 2, whether organizations are using fixed or dynamic credentials. Sprint 2 will be simplified since there is only one ask/call; it introduces the OAuth specification and the expectation is that all servers will expose it and clients will just use that to connect. 

* Communication between members of the Implementation and Testing group was discussed.  Participants should use their best judgement on communicating during testing.  Specific issues between clients and servers can be discussed via side channels.  However, if issues arise that might also apply to others, please elevate the discussion to the Argonaut Project Google group.

* Formalized testing with test scripts and objective results reporting is available through the participation of AEGIS and MITRE (Crucible).  Participants who would like to conduct such testing or develop/share test scripts can work with either of these participants directly.  AEGIS and MITRE are welcome to post more information on this on Argonaut Project Google Group.  

* A suggestion was made to provide references to open-source resources for those who are building FHIR clients or servers.  These will be added to the wiki and Argonaut Project website.   

* There was a request for a mid-point check-in and more active monitoring of the Sprints.  While it would be too difficult to have a mid-sprint call, we will actively monitor the results tracker, encourage reporting of results, and solicit mid-point questions/comments/feedback through the google group.  

