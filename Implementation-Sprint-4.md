# Medications and Single Sign-on

Argonaut Implementation Sprint 4 focuses on the scenario where a clinician launches a medication list app from within the EHR. The app is given EHR context using SMART's "EHR Launch Flow", meaning that it knows who the end-user is (single-sign-on via OpenID Connect) as well as the currently-open patient record. On successful launch, the app is authorized to view a set of patient-specific medication-related data.

## Overview: FHIR API Calls

FHIR provides a rich set of resource definitions for medication data. These include:

 * `MedicationStatement`, which expresses a high-level claim that a patient is (or is not) taking a specific drug, without further details about who prescribed it or how it was dispensed.
 * `MedicationOrder`, `MedicationDispense`, `MedicationAdministration`, which are more detailed, workflow-oriented resources describing exactly what was prescribed, how it was dispensed, and how it was administered to the patient.

The following search parameters must be supported at a minimum:

* `code`
* `identifier` 
* `medication`
* `patient`
* `status`
* `effectivedate` (for for `MedicationStatement`)
* `datewritten` (for `MedicationOrder`)
* `prescriber` (for `MedicationOrder`)

For this sprint, we ask EHRs to focus on two resources:

**`GET /Patient/{id}/MedicationOrder`** or **`GET /MedicationOrder?patient={id}`** Retrieve any medications where the EHR directly manages a prescription.

**`GET /Patient/{id}/MedicationStatement`** or **`GET /MedicationStatement?patient={id}`**  Retrieve any other medications, including patient-reported over-the-counter drugs, or drugs manage by an outside provider or system.

#### Notes
An EHR should expose current as well as past prescriptions and medication statements, for a complete record.

All drugs are coded with `RxNorm` (SCD, SBD, GPCK, BPCK, SCDG, SBDG, SCDF, or SBDF), per the [DAF profile](http://hl7-fhir.github.io/daf/medication-daf-dafmedication.html).

**The Argonaut Implementation Program now uses FHIR DSTU2**.

## Overview: Authorization 

This sprint builds further support for the SMART on FHIR OAuth 2.0 authorization process, by layering on support for SMART's "EHR Launch Flow" and single-sign-on with OpenID Connect. With this flow, existing EHR session context is passed to an app at launch time. In terms of SMART's [authorization guide](http://docs.smarthealthit.org/authorization/), we'll make the following assumptions:

1. EHR launch sequence only
2. Public clients and confidential clients are both supported
3. Access scopes include:
  * `launch` (to receive EHR context)
  * `patient/*.read` (to ensure a patient-specific access token), and
  * `openid profile` (to receive single-sign-on OIDC id token)
4. Two context parameters are returned to the app upon successful authorization:
  * `id_token` (OpenID Connect identity token)
  * `patient` (indicates the patient currently open in the EHR)