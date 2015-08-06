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
[Argonaut Document Access](http://argonautwiki.hl7.org/index.php?title=Argonaut_Document_Access) provides background on how the DocumentReference endpoint works — but note this guide is a work in progress, and our first sprint starts with just a subset of functionality.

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

 - [ ] A client has connected to a server and searched for available documents associated with a specified patient via `GET /Patient/{id}/DocumentReference`.

 - [ ] After retrieving a DocumentReference, a client has obtained the underlying document either by
  
   * Decoding the `DocumentReference.content.data` (base64 decode) or by
   * Dereferencing the `DocumentReference.content.url` (HTTP GET). 

## Success Criteria for Servers

 - [ ] A server developer has published server details (see above) to the [spreadsheet](https://docs.google.com/spreadsheets/d/10kczyW4cTStPm1CuRAZVNb9WSgbAAZVoG3DNZuj2uyo/edit#gid=0).

 - [ ] A server has exposed valid FHIR Patient resources via `GET /Patient/{id}`. These resources should be valid according to the [DAF Patient profile](http://hl7.org/fhir/2015May/patient-daf.html), which includes extensions for race and ethnicity.

 - [ ] A server has exposed valid FHIR DocumentReference resources via `GET /Patient/{id}/DocumentReference`, supporting at least two search parameters ("type" and "created"). These resources include document content, either by:
   * `DocumentReference.content.data` (base64 encoded) or by
   * `DocumentReference.content.url` (with data appropriately exposed for retrieval via HTTP `GET`)

 - [ ] A server has ensured that every API request includes a valid Authorization token, supplied via:

    Authorization: Bearer {server-specific-token-here}

 - [ ] A server has rejected any unauthorized requests by returning an HTTP `401 Unauthorized` response code.


## <a name="details"></a> Details

### `DocumentReference.type`
For the `DocumentReference` search API, each document should have a `type` explaining what kind of document it is — e.g. Clinical Summary, Discharge Summary, or Imaging Report.  When exposing C-CDA documents, this type code should be populated from the CDA document.code, meaning:

|Document type | Code | System |
|--------------|------|--------|
|Care Plan | `56447-6`|`http://loinc.org`|
|Consultation Note | `11488-4`|`http://loinc.org`|
|Continuity of Care Document | `34133-9`|`http://loinc.org`|
|Diagnostic Imaging Report | `18748-4`|`http://loinc.org`|
|Discharge Summary Note | `18842-5`|`http://loinc.org`|
|History and Physical | `34117-2`|`http://loinc.org`|
|Operative Note | `11504-8`|`http://loinc.org`|
|Procedure Note | `28570-0`|`http://loinc.org`|
|Progress Note | `11506-3`|`http://loinc.org`|
|Referral Note | `57133-1`|`http://loinc.org`|
|Transfer Summary | `18761-7`|`http://loinc.org`|

This means that a client can search for summary notes via:

    GET /Patient/{id}/DocumentReference?type=http://loinc.org|34133-9

### `DocumentReference.format`

Each `DocumentReference` also defines a `format` value that can provide specific details about the format of the document — over and above the content's MIME type. The community is still figuring out best practices for `format` values, but a list of recommended codes is provided [here](http://hl7-fhir.github.io/valueset-formatcodes.html). At the very least, C-CDA documents should have a format value of `urn:hl7-org:sdwg:ccda-structuredBody:1.1`.