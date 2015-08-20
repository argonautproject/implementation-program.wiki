# Patient Demographics & OAuth

Argonaut Implementation Sprint 2 focuses on a scenario where an end-user launches an app from outside of the EHR, and the app gets access to search demographics for a population of patients. That is, the app obtains "user-level" authorization to search whatever patients the end-user is allowed to see.

This sprint is the same as [Sprint 1](https://github.com/argonautproject/implementation-program/wiki/Implementation-Sprint-1) except that it adds OAuth for authorization.

## Overview: FHIR API Calls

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

This sprint introduces the SMART on FHIR OAuth 2.0 authorization process. SMART's authorization specs define a number of advanced features, including the ability to pass context from the EHR to a contained app, and to authorize access to a single patient record at a time — but for this sprint, we support only the most basic functionality: delegating a user's rights to an app. In terms of SMART's [authorization guide](http://fhir-docs.smarthealthit.org/argonaut-dev/authorization/), we'll make the following assumptions:

1. Standalone launch sequence only
2. Public clients and confidential clients are both supported
3. Access scopes limited to: `user/*.read`
4. No launch context is returned to the app
5. No single-sign-on (OpenID Connect) is required
