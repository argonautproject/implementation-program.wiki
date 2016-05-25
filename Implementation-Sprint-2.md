# Historical purposes only -- see re-sprints for updates!

#Authorization with OAuth 2     

##Sprint 2 Results
This Sprint is currently underway from Aug 24 - Sep 8 2015.  A summary will be posted here after completion of the sprint.

##Sprint 2 Instructions

**Please sign up!**
If you're working on a server, please complete the ["servers" tab of the Sprint 2 Spreadsheet](https://docs.google.com/spreadsheets/d/129IVLMFhy3HsuifG1TmLNOR4qpVAPC6HZMtMY2rvvBI/edit#gid=0). This time around you'll need to share details about how a developer can obtain OAuth client credentials (`client_id` for public apps, or a `client_id` and `client_secret` for confidential apps) as well as user login credentials. You might consider simply sharing a set of fixed credentials in this spreadsheet, or else directing users to a web page where they can complete self-service registration. If absolutely necessary, you can ask developers to e-mail you directly.

If you're working on a client, please complete the ["clients" tab of the Sprint 2 Spreadsheet](https://docs.google.com/spreadsheets/d/129IVLMFhy3HsuifG1TmLNOR4qpVAPC6HZMtMY2rvvBI/edit#gid=1751978861).

The call is to build on Sprint 1, exposing the same set of FHIR API with the addition of a FHIR Conformance Statement to help with the authorization process. The biggest change with Sprint 2 is instead of having a few ways to be authorized and talk to a server, the focus will be on one programmatically defined method using the basic OAuth 2 profile which allows a user to give read-only permission in an app. 

During this sprint more details need to be shared by servers regarding how a developer can obtain OAuth client credentials.  Organizations are encouraged to share a set of fixed credentials (client_id for public apps, or a client_id and client_secret for confidential apps) in the spreadsheet, or direct participants to a web page where they can complete self-service registration. A step by step sequence and expected interactions are provided on the wiki. 

**PLEASE** share detailed descriptions of your testing steps and results in the Sprint 2 tracking sheet.  No descriptive detail is too small or trivial – google has plenty of server space!  Also, if you have negative results, please provide examples or screenshots where possible.  We have added a little structure to allow feedback by testing step.  We can add more in future sprints if desired.


## Sprint 2 Script

### Patient Demographics, Conformance, OAuth

Argonaut Implementation Sprint 2 focuses on a scenario where an end-user launches an app from outside of the EHR, and the app gets access to search demographics for a population of patients. That is, the app obtains "user-level" authorization to search whatever patients the end-user is allowed to see.

This sprint builds directly on [Sprint 1](https://github.com/argonautproject/implementation-program/wiki/Implementation-Sprint-1), adding a FHIR conformance statement and a basic OAuth 2 implementation for authorization.

### Overview: FHIR API Calls

Sprint 2 builds on the demographics call from Sprint 1:

**`GET /Patient?[parameters]`** See [Sprint 1](https://github.com/argonautproject/implementation-program/wiki/Implementation-Sprint-1) for details.

We also add support for a server-specific FHIR Conformance statement, which is a necessary component for endpoint discovery in the authorization protocol. The API call looks like:

**`GET /metadata`** or (equivalently) **`OPTIONS /`** Obtain the FHIR conformance statement for this RESTful server. Each server's metadata must include SMART's [endpoint discovery extensions](http://fhir-docs.smarthealthit.org/argonaut-dev/authorization/conformance-statement/) to enable the OAuth 2.0 process described below.

#### Notes
Until publication of FHIR DSTU2 (~September), all **Argonaut Implementation efforts will use the [May 2015 DSTU2 Preview](http://hl7.org/fhir/2015May/index.html)**. We will not track the flurry of (mostly minor) changes leading up to the final publication of DSTU2, to avoid aiming at a moving target.

### Overview: Authorization 

This sprint introduces the SMART on FHIR OAuth 2.0 authorization process. SMART's authorization specs define a number of advanced features, including the ability to pass context from the EHR to a contained app, and to authorize access to a single patient record at a time — but for this sprint, we support only the most basic functionality: delegating a user's rights to an app. In terms of SMART's [authorization guide](http://fhir-docs.smarthealthit.org/argonaut-dev/authorization/), we'll make the following assumptions:

* Standalone launch sequence only
* Public clients and confidential clients are both supported
* Access scopes are limited to: `user/*.read`, meaning that a client can read any data that the authorizing user is permitted to see.
* No launch context is returned to the app
* No single-sign-on (OpenID Connect) is required

To summarize the expected interactions in this flow, we'll see:

1. Client is configured with a server's FHIR base URL
2. Client uses that base URL to discover the server's `authorize` and `token` endpoints
3. Client redirects a user's browser to the servers `authorize` endpoint, asking for the `user/*.read` scope
4. Server authenticates the end-user and optionally, satisfies any desired security policies. For instance, this could include asking the user for approval (e.g. "do you want to give {app name} permission to see all of the data that you can see"?)
5. On approval, server redirects the user's browser back to client with an authorization code
6. Client obtains an access token via POST to the server's `token` endpoint (supplying the authorization code from step 5)
7. Client uses the access token to issue FHIR API calls

#### Client quick-start

If you want a very simple client that you can try out, we've prepared a [tiny example here](https://github.com/jmandel/argonaut-sprint-2-example-client).

#### Notes on Authorization

Standing up a full OAuth 2.0 implementation requires getting a number of details right. A number of us will be working on automated testing tools to help identify common problems, but here's a few items that server developers should look out for:

 * Make sure to verify the `aud` parameter at the "authorize" endpoint
 * Make sure to validate a client's `redirect_uri` using strict string matching
 * Make sure to echo `state` back to clients in the post-authorization redirect
 * To ensure that web-based client apps work as expected please enable Cross-Origin Resource Sharing on your server. The "debugging" section of [this tutorial](http://fhir-docs.smarthealthit.org/argonaut-dev/tutorials/server-quick-start/) has some details on CORS configuration

### Success Criteria for Clients

 - [ ] A client developer has published client details (see above) to the [spreadsheet](https://docs.google.com/spreadsheets/d/129IVLMFhy3HsuifG1TmLNOR4qpVAPC6HZMtMY2rvvBI/edit#gid=1751978861).

 - [ ] A client developer has viewed the spreadsheet to obtain configuration details for all servers.

 - [ ] A client has obtained a `client_id` (and `client_secret` if it's a confidential app) to communicate with an authorization server

 - [ ] A client developer has obtained login credentials to sign into an authorization server

 - [ ] A client has been configured with a server's FHIR base url, and using that URL has performed endpoint discovery via `GET /metadata`.

 - [ ] After performing endpoint discovery, a client has initiated an authorization process with a server by redirecting to its `authorize` endpoint with all required parameters (including `scope=user/*.read`) and has completed the process by accessing the server's `token` endpoint.

 - [ ] A client has obtained an access token at the successful completion of the authorization process

 - [ ] A client can use that access token to search for Patient resources

### Success Criteria for Servers

 - [ ] A server developer has published server details (see above) to the [spreadsheet](https://docs.google.com/spreadsheets/d/129IVLMFhy3HsuifG1TmLNOR4qpVAPC6HZMtMY2rvvBI/edit#gid=0).

 - [ ] A server has exposed a FHIR conformance statement at `GET /metadata` and `OPTIONS /`, including  SMART's [endpoint discovery extensions](http://fhir-docs.smarthealthit.org/argonaut-dev/authorization/conformance-statement/).

 - [ ] A server has exposed valid FHIR Patient resources via `GET /Patient/{id}`. These resources should be valid according to the [DAF Patient profile](http://hl7.org/fhir/2015May/patient-daf.html), which includes extensions for race and ethnicity.

 - [ ] A server has exposed a Patient search endpoint  via `GET /Patient?[parameters]`, supporting at least the following search parameters: `name`,  `family`,  `given`, `identifier`, `gender`, and `birthdate`

- [ ] A server has implemented SMART's standalone launch flow with support for the `user/*.read` scope.

- [ ] A server has ensured that every API request includes a valid Authorization token, supplied via:

          Authorization: Bearer {non-expired-token-here}

- [ ] A server has rejected any unauthorized requests by returning an HTTP `401 Unauthorized` response code.

