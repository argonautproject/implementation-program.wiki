# Quantitative Labs (and refresh tokens)

Argonaut Implementation Sprint 6 begins support for laboratory results, with a focus on quantitative results using the FHIR Observation resource. On the security side, we add support for OAuth 2.0 `refresh_token`s, which allow apps to receive long-lasting access.

## Sprint 6 Instructions

**Please sign up!**

If you're working on a server, please complete the ["servers" tab of the Sprints Spreadsheet](https://docs.google.com/spreadsheets/d/17Tqtl_1iO-zhRfBHpQY7eU0kU_9oHvOx08CGDZIpKUc/edit#gid=0). **You'll need to update the `status` flag to indicate whether you've begun work (or completed work), so clients will know when to start testing.** You'll also share details about how a developer can obtain OAuth client credentials (`client_id` for public apps, or a `client_id` and `client_secret` for confidential apps) as well as user login credentials. You might consider simply sharing a set of fixed credentials in this spreadsheet, or else directing users to a web page where they can complete self-service registration. If absolutely necessary, you can ask developers to e-mail you directly.

If you're working on a client, please complete the ["clients" tab of the Sprints Spreadsheet](https://docs.google.com/spreadsheets/d/17Tqtl_1iO-zhRfBHpQY7eU0kU_9oHvOx08CGDZIpKUc/edit#gid=1751978861). You'll also need to update the `status` flag to indicate whether you've begun work (or completed work).

## Overview: FHIR API Calls

For this sprint, EHRs should add support for:

**`GET /Patient/{id}/Observation`** or **`GET /Observation?patient={id}`** Retrieve any Observations about a given Patient. Our focus for Sprint 6 is on quantitative lab observations. **TODO**: specify a set of LOINC codes and units for frequent lab tests.

#### Notes
**The Argonaut Implementation Program now uses FHIR DSTU2**.

## Overview: Authorization 

This sprint builds out support for OAuth 2.0 refresh tokens. For full details, see SMART's [table of scopes](http://docs.smarthealthit.org/authorization/scopes-and-launch-context/) and the [authorization guide](http://docs.smarthealthit.org/authorization#step-5), but briefly:

1. At authorization time, an app asks for the `offline_access`. This scope indicates to the server that a long-lasting refresh token is desired.
2. After launch, if the request has been approved, the app will receive a `refresh_token` as part of its access token response.
3. Once the `access_token` expires, the app can ask for a new one by using its `refresh_token`.
