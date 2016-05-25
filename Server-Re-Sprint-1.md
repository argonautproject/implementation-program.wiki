When: 5/25/2016 — 6/14/2016  
Check-in call: Wednesday 5/25 3-4PM ET: [Registration Link](https://attendee.gotowebinar.com/register/6654948433553692164)

# What's a "Re-Sprint"?

Since the Argonaut Implementation Program began in 2015, we've come a long way. We've gained early implementation experience working with FHIR DSTU2 and the Data Access Framework profiles — and we've produced updated guidance based on this experience. We're running a series of "Re-Sprints" with three goals:

1. Ensure we have a chance to battle-test our latest "best practices" in time for MU3
2. Help existing Argonaut implementers come up to speed
3. Provide an easy on-ramp for new Argonaut implementers 

# Each Re-Sprint follows a common format

### Sign up

If you're working on a server, please complete the ["servers" tab of the Sprints Spreadsheet](https://docs.google.com/spreadsheets/d/17Tqtl_1iO-zhRfBHpQY7eU0kU_9oHvOx08CGDZIpKUc/edit#gid=0). **You'll need to update the `status` flag to indicate whether you've begun work (or completed work), so clients will know when to start testing.** You'll also share details about how a developer can obtain **OAuth client credentials** (`client_id` for public apps, or a `client_id` and `client_secret` for confidential apps) as well as **user login credentials. The preferred approach is to direct users to a web page where they can complete self-service registration. (If absolutely necessary, you can ask developers to e-mail you directly.)

If you're working on a client, please complete the ["clients" tab of the Sprints Spreadsheet](https://docs.google.com/spreadsheets/d/17Tqtl_1iO-zhRfBHpQY7eU0kU_9oHvOx08CGDZIpKUc/edit#gid=1751978861). You'll also need to update the `status` flag to indicate whether you've begun work (or completed work).

### Work on your FHIR API implementation
Each Sprint defines a set of FHIR API objectives. Rather than re-hashing all of the details here, we'll simply point to the [Argonaut Implementation Guide](http://argonautwiki.hl7.org/index.php?title=Implementation_Guide) so you can see what's expected. 

### Work on your OAuth implementation

While we won't break down the OAuth objectives sprint-by-sprint, the expectation is that servers will follow Argonaut's best-practice approach by implementing the OAuth2-based [SMART on FHIR authorization specification](http://docs.smarthealthit.org/authorization). To make this more approachable for new implementers, you can think about handling security in four parts:

1. **open server**. Before you get OAuth working, and even once you have an OAuth-secured server, it can be helpful to host sample data at a totally unprotected https endpoint. This facilitates testing, debugging, and exploration

2. **Standalone launch**. Following SMART's "standalone launch" flow means that the user (patient, or clinician) can begin by launching an app, and from there can engage in a "connect to my EHR" workflow. This approach is suitable for MU3 patient API access.

3. **EHR launch**. Following SMART's "EHR launch" flow means that the user (patient, or clinician) can begin from the EHR or potal, and launch an app from there, ensuring that the app learns the context about the surrounding EHR or portal environment. This approach is suitable for embedding 
apps in an EHR or portal.

4. **Single Sign-on**. Using the OAuth2-based OpenID Connect framework for single sign-on, your authorization server can "vouch for" a user's identity. This helps ensure that users don't need to create a new account, with new credentials, for every app they use. This approach to SSO can be used with either of SMART's launch flows.

---

# Re-Sprint 1 Details: Patient, Allergies, Problems & Health Concerns

In Re-Sprint 1, we'll get up to speed on Argonaut's updated implementation guidance for [Patient](http://argonautwiki.hl7.org/index.php?title=Patient), [Allergies](http://argonautwiki.hl7.org/index.php?title=Allergies), [Problems & Health Concerns](http://argonautwiki.hl7.org/index.php?title=Problems_and_Health_Concerns). Please follow these links to learn what's expected for each data type.