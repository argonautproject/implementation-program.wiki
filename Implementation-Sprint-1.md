# Demographics & Documents

### What we need from you up front!

#### **Every server shares** in the [Sprint 1 Spreadsheet](https://docs.google.com/spreadsheets/d/10kczyW4cTStPm1CuRAZVNb9WSgbAAZVoG3DNZuj2uyo/edit#gid=0):

 * Organization name and contact
 * FHIR endpoint URL
 * List of FHIR Patient IDs (that is, `Patient.id`, not `Patient.identifier`)
 * Authorization token(s), which are simple fixed values for now (Note: some servers, including Argonaut's reference server, may need to issue different tokens to different clients for policy reasons)

#### **Every client shares** in the [Sprint 1 Spreadsheet](https://docs.google.com/spreadsheets/d/10kczyW4cTStPm1CuRAZVNb9WSgbAAZVoG3DNZuj2uyo/edit#gid=0):


 * Organization name and contact
 * Public demo URL if available

## Overview: FHIR API Calls

Welcome to Argonaut's first implementation sprint!

We'll focus on the basics, beginning with **two FHIR API calls** that every participating server should expose, and every participating client should invoke:

**`GET /Patient/{id}`** Retrieve a patient's basic demographics and identifiers, given a unique patient id. Think of this as the "Hello world" of FHIR.  

Sprint 2 focuses on cross-patient demographics search, using a single FHIR API call:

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

## Overview: Authorization 

The first Argonaut sprint will focus on getting data services up and running even before a complete authorization flow is implemented. This way we can ensure that all participating servers have correctly exposed FHIR API endpoints before we lock those endpoints down with a full OAuth approval process.

So for this first sprint, each server will publish its FHIR endpoint URL along with an access token that clients can include in an HTTP Authorization header with each API call:

    Authorization: Bearer {server-specific-token-here}

This access token will be in the form of an OAuth bearer token, and will be presented just like an OAuth bearer token, but clients won't go through the OAuth dance to obtain it, and servers won't need to support the OAuth approval dance quite yet.

**This is a first step** toward what we'll tackle in later sprints: a full-on OAuth 2.0 implementation. (Of course,  if you're looking to dive in early to Argonaut's [SMART on FHIR OAuth profile](http://fhir-docs.smarthealthit.org/argonaut-dev/authorization/), we'll be happy to provide support!)


## Success Criteria for Clients

 - [ ] A client developer has published client details (see above) to the [spreadsheet](https://docs.google.com/spreadsheets/d/10kczyW4cTStPm1CuRAZVNb9WSgbAAZVoG3DNZuj2uyo/edit#gid=0).

 - [ ] A client developer has viewed the spreadsheet to obtain configuration details for all servers.

 - [ ] A client is configured to query to a server using a pre-specified authorization token.

 - [ ] A client has connected to a server and fetched patient demographics via `GET /Patient/{id}`.

 - [ ] A client has connected to a server and searched through available Patients via `GET /Patient?[parameters]`.

## Success Criteria for Servers

 - [ ] A server developer has published server details (see above) to the [spreadsheet](https://docs.google.com/spreadsheets/d/10kczyW4cTStPm1CuRAZVNb9WSgbAAZVoG3DNZuj2uyo/edit#gid=0).

 - [ ] A server has exposed valid FHIR Patient resources via `GET /Patient/{id}`. These resources should be valid according to the [DAF Patient profile](http://hl7.org/fhir/2015May/patient-daf.html), which includes extensions for race and ethnicity.

 - [ ] A server has exposed a Patient search endpoint  via `GET /Patient?[parameters]`, supporting at least the following search parameters:

 * `name`
 * `family`
 * `given`
 * `identifier`
 * `gender`
 * `birthdate`

 - [ ] A server has ensured that every API request includes a valid Authorization token, supplied via:

    Authorization: Bearer {server-specific-token-here}

 - [ ] A server has rejected any unauthorized requests by returning an HTTP `401 Unauthorized` response code.
