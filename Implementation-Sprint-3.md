# Share a patient's documents

Argonaut Implementation Sprint 3 focuses on the scenario where a user approves an app with limited permissions, scoped down to a a single patient record. The app will have access to patient demographics and any "documents" available about that patient.

## Overview: FHIR API Calls

**`GET /Patient/{id}`** Retrieve a patient's basic demographics and identifiers, given a unique patient id.

**`GET /Patient/{id}/DocumentReference?type={}&created={}`** Search for available documents about a patient, given a unique patient id. Optional search parameters can filter results on:

 * `type` a code describing this document ([see below](#details) for details)
 * `created` creation date

#### Notes
[Argonaut Document Access](http://argonautwiki.hl7.org/index.php?title=Argonaut_Document_Access) provides background on how the DocumentReference endpoint works — but note this guide is a work in progress, and our first sprint starts with just a subset of functionality.

Until publication of FHIR DSTU2 (~September), all **Argonaut Implementation efforts will use the [May 2015 DSTU2 Preview](http://hl7.org/fhir/2015May/index.html)**. We will not track the flurry of (mostly minor) changes leading up to the final publication of DSTU2, to avoid aiming at a moving target.

## Overview: Authorization 

This sprint builds on our introduction to the SMART on FHIR OAuth 2.0 authorization process. Recall that in Sprint 2, we authorized access at a very coarse level, delegating all of a user's read privileges to an app. This time, we add support for apps that don't need access to an entire population of patient records, but instead require just one record. We accomplish this through a set of "launch scopes". In terms of SMART's [authorization guide](http://fhir-docs.smarthealthit.org/argonaut-dev/authorization/), we'll make the following assumptions:

1. Standalone launch sequence only
2. Public clients and confidential clients are both supported
3. Access scopes include: 
  * `launch/patient` (indicates to the EHR that a single patient must be selected to complete the launch process)
  * `patient/*.read` (to ensure a patient-specific access token)
4. Onecontext parameter is returned to the app upon successful authorization:
  *  `patient` (indicates the patient currently open in the EHR)

5. No single-sign-on (OpenID Connect) is required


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
