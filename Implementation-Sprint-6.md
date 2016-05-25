# Historical purposes only -- see re-sprints for updates!

# Quantitative Labs (and refresh tokens)


Argonaut Implementation Sprint 6 begins support for laboratory results. To provide very specific guidance in this first lab-related sprint, we address two common quantitative lab panels: the Comprehensive Metabolic Panel and the Complete Blood Count (without differential). On the security side, we add support for OAuth 2.0 `refresh_token`s, which allow apps to receive long-lasting access.

## Sprint 6 Instructions

**Please sign up!**

If you're working on a server, please complete the ["servers" tab of the Sprints Spreadsheet](https://docs.google.com/spreadsheets/d/17Tqtl_1iO-zhRfBHpQY7eU0kU_9oHvOx08CGDZIpKUc/edit#gid=0). **You'll need to update the `status` flag to indicate whether you've begun work (or completed work), so clients will know when to start testing.** You'll also share details about how a developer can obtain OAuth client credentials (`client_id` for public apps, or a `client_id` and `client_secret` for confidential apps) as well as user login credentials. You might consider simply sharing a set of fixed credentials in this spreadsheet, or else directing users to a web page where they can complete self-service registration. If absolutely necessary, you can ask developers to e-mail you directly.

If you're working on a client, please complete the ["clients" tab of the Sprints Spreadsheet](https://docs.google.com/spreadsheets/d/17Tqtl_1iO-zhRfBHpQY7eU0kU_9oHvOx08CGDZIpKUc/edit#gid=1751978861). You'll also need to update the `status` flag to indicate whether you've begun work (or completed work).

## Overview: FHIR API Calls

For this sprint, EHRs should add support for:

**`GET /Patient/{id}/DiagnosticReport`** or **`GET /DiagnosticReport?patient={id}`** Retrieve any Laboratory Diagnostic Reports about a given patient

**`GET /Patient/{id}/Observation`** or **`GET /Observation?patient={id}`** Retrieve any Observations about a given Patient. 

Our focus for Sprint 6 is on quantitative lab observations. Other kinds of Diagnostic Reports and Observations may be ignored. As an initial step, we will be focusing on final reports for Comprehensive metabolic panel and Complete Blood Count. 

### Lab results use `DiagnosticReport` and `Observation`

`DiagnosticReport`: A diagnostic report with both a code and a category.

* MUST have `status`, `category`, `code`, `subject`, `effective[x]`, `issued`, `performer`, and at least one `result` 
* SHOULD have an `identifier`, `presentedForm`, and `text` narrative 
* MAY have additional details (see http://hl7.org/fhir/diagnosticreport.html#resource)
* *todo*: DAF requires `request` (a DiagnosticOrder reference), but this use case doesn't. 

`Observation`: An observation with a code, a value, and units, as specified below.

* MUST have `status`, `category`, `code`, `subject`, and either `value[x]` or `dataAbsentReason`
* SHOULD have `effective[x]`, and `referenceRange`
* MAY have additional details (see http://hl7.org/fhir/observation.html#resource)

### Comprehensive Metabolic Panel

`DiagnosticReport` must include the following `category` and `code`:

```
"category": {
  "coding": [{
    "system": "http://hl7.org/fhir/v2/0074",
    "code": "CH",
    "display": "Chemistry"}]
}

"code": {
  "coding": [{
    "system": "http://loinc.org",
    "code": "24323-8",
    "display": "Comprehensive metabolic 2000 panel - Serum or Plasma"}]
}
```

`Observation`s must include the following `category`:

```
"category": {
  "coding": [{
    "system": http://hl7.org/fhir/observation-category",
    "code": "laboratory",
    "display": "Laboratory"}]
}
```

... and must have `code`s (from `http://loinc.org`) and units according to the following table:

| Test | LOINC Code | Units |
|------|------------|-------|
| Sodium | `2951-2` | `mmol/L`  |
| Potassium | `2823-3` | `mmol/L`  |
| Chloride | `2075-0` | `mmol/L`  |
| Carbon dioxide, total | `2028-9` | `mmol/L`  |
| Blood urea nitrogen | `3094-0` | `mg/dL`  |
| Creatinine | `2160-0` | `mg/dL`  |
| Glucose | `2345-7` | `mg/dL`  |
| Calcium | `17861-6` | `mg/dL`  |
| Protein | `2885-2` | `g/dL`  |
| Albumin | `1751-7` | `g/dL`  |
| Total Bilirubin | `1975-2` | `mg/dL`  |
| Alkaline phosphatase | `6768-6` | `U/L`  |
| Alanine aminotransferase | `1742-6` | `U/L`  |
| Aspartate aminotransferase | `1920-8` | `U/L`  |

### Complete Blood Count


`DiagnosticReport` must include the following `category` and `code`:

```
"category": {
  "coding": [{
    "system": "http://hl7.org/fhir/v2/0074",
    "code": "HM",
    "display": "Hematology"}]
}

"code": {
  "coding": [{
    "system": "http://loinc.org",
    "code": "58410-2",
    "display": "Complete blood count (hemogram) panel - Blood by Automated count"}]
}
```


`Observation`s must include the following `category`:

```
"category": {
  "coding": [{
    "system": http://hl7.org/fhir/observation-category",
    "code": "laboratory",
    "display": "Laboratory"}]
}
```

... and must have `code`s (from `http://loinc.org`) and units according to the following table:


| Test | LOINC Code | Units |
|------|------------|-------|
| Leukocytes | `6690-2` | `10*3/uL`  |
| Erythrocytes | `789-8` | `10*6/uL`  |
| Hemoglobin | `718-7` | `g/dL`  |
| Hematocrit | `4544-3` | `%`  |
| Erythrocyte mean corpuscular volume | `787-2` | `fL`  |
| Erythrocyte mean corpuscular hemoglobin | `785-6` | `pg`  |
| Erythrocyte mean corpuscular hemoglobin concentration | `786-4` | `g/dL`  |
| Erythrocyte distribution width [Entitic volume] | `21000-5` | `fL`  |
| Erythrocyte distribution width [Ratio] | `788-0` | `%`  |
| Platelets | `777-3` | `10*3/uL`  |
| Platelet distribution width | `32207-3` | `fL`  |
| Platelet mean volume | `32623-1` | `fL`  |

Note that systems can publish additional Diagnostic Reports, and the Comprehensive Metabolic Panel and Complete Blood Count reports may contain other observations, but for the observations listed above, the correct codes, categories, and units must be used.

#### Notes
**The Argonaut Implementation Program now uses FHIR DSTU2**.

## Overview: Authorization 

This sprint builds out support for OAuth 2.0 refresh tokens. For full details, see SMART's [table of scopes](http://docs.smarthealthit.org/authorization/scopes-and-launch-context/) and the [authorization guide](http://docs.smarthealthit.org/authorization#step-5), but briefly:

1. At authorization time, an app asks for the `offline_access`. This scope indicates to the server that a long-lasting refresh token is desired.
2. After launch, if the request has been approved, the app will receive a `refresh_token` as part of its access token response.
3. Once the `access_token` expires, the app can ask for a new one by using its `refresh_token`.
