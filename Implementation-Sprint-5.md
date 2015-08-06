# Problems, Allergies, and App Integration

Argonaut Implementation Sprint 5 focuses on the scenario where a clinician launches a care management app from within the EHR. Building on Sprint 4's objectives, we add support for exposing a patient's problem list, and allergy list as well as more advanced app/EHR integration using additional parameters in SMART's "EHR Launch Flow". 

## Overview: FHIR API Calls

For this sprint, EHRs should add support for:

**`GET /Patient/{id}/Condition`** Retrieve any conditions (problems) on a patient's list, including current as well as resolved conditions, all coded in SNOMED CT per the [DAF profile](http://hl7-fhir.github.io/daf/condition-daf-dafcondition.html).

**`GET /Patient/{id}/AllergyIntolerance`** Retrieve any allegies on a patient's list. Values are coded in NDF-RT (for drug class allergies), RxNorm (for drug ingredient allergies), UNII (for other substance allergies), or SNOMED CT (if all else fails).

#### Notes
Until publication of FHIR DSTU2 (~September), all **Argonaut Implementation efforts will use the [May 2015 DSTU2 Preview](http://hl7.org/fhir/2015May/index.html)**. We will not track the flurry of (mostly minor) changes leading up to the final publication of DSTU2, to avoid aiming at a moving target.

## Overview: Authorization 

This sprint builds on Sprint 4's authorization scenario, adding two more context parameters to the launch response, both designed to improve the visual integration of third-party apps within a surrounding EHR system:
 * `need_patient_banner` indicates whether the app is responsible for displaying a demographic banner identifying the patient (should be set to `true` when an EHR does not already display such data in a frame around the app)
 * `smart_style_url` indicates a set of style parameters (preferred colors, etc.) that the app may want to use ([see here](http://fhir-docs.smarthealthit.org/argonaut-dev/authorization/scopes-and-launch-context/) for details)

In terms of SMART's [authorization guide](http://fhir-docs.smarthealthit.org/argonaut-dev/authorization/), we'll make the following assumptions:

1. EHR launch sequence only
2. Public clients and confidential clients are both supported
3. Access scopes include:
  * `launch` (to receive EHR context)
  * `patient/*.read` (to ensure a patient-specific access token), and
  * `openid profile` (to receive single-sign-on OIDC id token)
4. Two context parameters are returned to the app upon successful authorization:
  * `id_token` (OpenID Connect identity token)
  * `patient` (indicates the patient currently open in the EHR)
  * `need_patient_banner` (indicates whether the app should display a banner showing patient demographics)
  * `smart_style_url` (indicates a set of styling parameters that the app may want to use)