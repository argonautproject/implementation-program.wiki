# Historical purposes only -- see re-sprints for updates!

# Problems, Allergies, App Integration

Argonaut Implementation Sprint 5 focuses on the scenario where a clinician launches a care management app from within the EHR. Building on Sprint 4's objectives, we add support for exposing a patient's problem list, and allergy list as well as more advanced app/EHR integration using additional parameters in SMART's "EHR Launch Flow". 

## Sprint 5 Instructions

**Please sign up!**

If you're working on a server, please complete the ["servers" tab of the Sprints Spreadsheet](https://docs.google.com/spreadsheets/d/17Tqtl_1iO-zhRfBHpQY7eU0kU_9oHvOx08CGDZIpKUc/edit#gid=0). **This time around you'll need to update the `status` flag to indicate whether you've begun work (or completed work), so clients will know when to start testing.** You'll also share details about how a developer can obtain OAuth client credentials (`client_id` for public apps, or a `client_id` and `client_secret` for confidential apps) as well as user login credentials. You might consider simply sharing a set of fixed credentials in this spreadsheet, or else directing users to a web page where they can complete self-service registration. If absolutely necessary, you can ask developers to e-mail you directly.

If you're working on a client, please complete the ["clients" tab of the Sprints Spreadsheet](https://docs.google.com/spreadsheets/d/17Tqtl_1iO-zhRfBHpQY7eU0kU_9oHvOx08CGDZIpKUc/edit#gid=1751978861). You'll also need to update the `status` flag to indicate whether you've begun work (or completed work).

## Overview: FHIR API Calls

For this sprint, EHRs should add support for:

**`GET /Patient/{id}/Condition`** or **`GET /Condition?patient={id}`** Retrieve any conditions (problems) on a patient's list, including current as well as resolved conditions, all coded in SNOMED CT per the [DAF profile](http://hl7-fhir.github.io/daf/condition-daf-dafcondition.html).

**`GET /Patient/{id}/AllergyIntolerance`** or **`GET /AllergyIntolerance?patient={id}`** Retrieve any allegies on a patient's list. Values are coded in NDF-RT (for drug class allergies), RxNorm (for drug ingredient allergies), UNII (for other substance allergies), or SNOMED CT (if all else fails).

#### Notes
**The Argonaut Implementation Program now uses FHIR DSTU2**.

## Overview: Authorization 

This sprint builds on Sprint 4's authorization scenario, adding two more context parameters to the launch response, both designed to improve the visual integration of third-party apps within a surrounding EHR system:
 * `need_patient_banner` indicates whether the app is responsible for displaying a demographic banner identifying the patient (should be set to `true` when an EHR does not already display such data in a frame around the app)
 * `smart_style_url` indicates a set of style parameters (preferred colors, etc.) that the app may want to use ([see here](http://fhir-docs.smarthealthit.org/argonaut-dev/authorization/scopes-and-launch-context/) for details)

In terms of SMART's [authorization guide](http://fhir-docs.smarthealthit.org/argonaut-dev/authorization/), we'll make the following assumptions:

1. EHR launch sequence only
2. Public clients and confidential clients are both supported
3. Access scopes include:
  * `launch/patient` (to receive EHR patient context)
  * `patient/*.read` (to ensure a patient-specific access token), and
  * `openid profile` (to receive single-sign-on OIDC id token)
4. The followinng context parameters are returned to the app upon successful authorization:
  * `id_token` (OpenID Connect identity token)
  * `patient` (indicates the patient currently open in the EHR)
  * `need_patient_banner` (indicates whether the app should display a banner showing patient demographics)
  * `smart_style_url` (indicates a set of styling parameters that the app may want to use)
