# Historical purposes only -- see re-sprints for updates!

# Vital Signs

Argonaut Implementation Sprint 7 adds support for vital signs. We want to ensure that vital signs are represented as individual resources, but also grouped explicitly into sets (e.g. heart rate, blood pressure, respiratory rate should be associated so they can be interpreted as a set).

## Sprint 7 Instructions

**Please sign up!**

If you're working on a server, please complete the ["servers" tab of the Sprints Spreadsheet](https://docs.google.com/spreadsheets/d/17Tqtl_1iO-zhRfBHpQY7eU0kU_9oHvOx08CGDZIpKUc/edit#gid=0). **You'll need to update the `status` flag to indicate whether you've begun work (or completed work), so clients will know when to start testing.** You'll also share details about how a developer can obtain OAuth client credentials (`client_id` for public apps, or a `client_id` and `client_secret` for confidential apps) as well as user login credentials. You might consider simply sharing a set of fixed credentials in this spreadsheet, or else directing users to a web page where they can complete self-service registration. If absolutely necessary, you can ask developers to e-mail you directly.

If you're working on a client, please complete the ["clients" tab of the Sprints Spreadsheet](https://docs.google.com/spreadsheets/d/17Tqtl_1iO-zhRfBHpQY7eU0kU_9oHvOx08CGDZIpKUc/edit#gid=1751978861). You'll also need to update the `status` flag to indicate whether you've begun work (or completed work).

## Overview: FHIR API Calls

For this sprint, EHRs should build on Sprint 6's support for:

**`GET /Patient/{id}/Observation`** or **`GET /Observation?patient={id}`** Retrieve any Observations about a given Patient. 

Our focus for Sprint 7 is on vital signs, which can be identified with codes in the table below. Note that it's possible to search for vital signs at the grouping level (that is, search for "all sets of vital signs" via `?code=http://loinc.org|8716-3`) or at the individual level (for example, search for "all heart rates" via `?code=http://loinc.org|8867-4`). It's also possible to find vital signs at all levels via `?category=http://hl7.org/fhir/observation-category|vital-signs`

For full details, and examples see **[Argonaut Vital Signs](http://argonautwiki.hl7.org/index.php?title=Vital_Signs)**.

### Vital Sign Observations

All vital sign Observations must include the following `category`:

```
"category": {
  "coding": [{
    "system": "http://hl7.org/fhir/observation-category",
    "code": "vital-signs",
    "display": "Vital Signs"}]
}
```

... and must have a `code` (from `http://loinc.org`) and `valueQuantity.unit` (from `http://unitsofmeasure.org`) according to the following table:

| Vital | LOINC&nbsp;Code| Units | Notes |
|------|------------|-------|-------|
| Vital Signs | `8716-3` | — | This is the top-level grouping structure for a set of vital signs.  It has no `value`; instead, it just includes `related` links (with `type`=`has-member`) to the Observations in this set (e.g. respiratory rate, heart rate, BP)|
| Respiratory Rate | `9279-1` |`/min` | |
| Heart rate | `8867-4` | `/min` | |
| Oxygen saturation | `59408-5` | `%` | [LOINC has deprecated](http://s.details.loinc.org/LOINC/2710-2.html) the previous term (`2710-2`) |
| Body temperature | `8310-5` | `Cel` | |
| Body height | `8302-2` | `cm` | |
| Body length | `8306-3` | `cm` | Like height, but lying down|
| Head circumference | `8287-5` | `cm`| |
| Body weight | `3141-9` | `g`, `kg`| |
| Body mass index | `39156-5` | `kg/m2` | |
| Body surface area | `3140-1` | `m2` | |
| Blood pressure systolic and diastolic | `55284-4` | — | This is a grouping structure. It has no `value` but contains at least one `component` (systolic and/or diastolic). |
| Systolic blood pressure |`8480-6` | `mm[Hg]` | This lives in `component` on a "systolic and diastolic" Observation|
| Diastolic blood pressure | `8462-4` | `mm[Hg]` | This lives in `component` on a "systolic and diastolic" Observation|
| Mean blood pressure | `8478-0` | `mm[Hg]` | (Infrequently used. Discussion question: when populated, should this be a standalone observation rather than a `component` of a parent blood pressure? Josh thinks so.) |


## Open Questions

1. Can we agree to restrict to metric units, one unit per LOINC?
2. Where should mean BP be populated, if anywhere?


### Example of a blood pressure

```
{
  "resourceType": "Observation",
  "id": "691-bp",
  "status": "final",
  "category": {
    "coding": [
      {
        "system": "http://hl7.org/fhir/observation-category",
        "code": "vital-signs",
        "display": "Vital Signs"
      }
    ],
    "text": "Vital Signs"
  },
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "55284-4",
        "display": "Blood pressure systolic and diastolic"
      }
    ],
    "text": "Blood pressure systolic and diastolic"
  },
  "subject": {
    "reference": "Patient/1186747"
  },
  "encounter": {
    "reference": "Encounter/691"
  },
  "effectiveDateTime": "1999-07-02",
  "component": [
    {
      "code": {
        "coding": [
          {
            "system": "http://loinc.org",
            "code": "8480-6",
            "display": "Systolic blood pressure"
          }
        ],
        "text": "Systolic blood pressure"
      },
      "valueQuantity": {
        "value": 109,
        "unit": "mmHg",
        "system": "http://unitsofmeasure.org",
        "code": "mm[Hg]"
      }
    },
    {
      "code": {
        "coding": [
          {
            "system": "http://loinc.org",
            "code": "8462-4",
            "display": "Diastolic blood pressure"
          }
        ],
        "text": "Diastolic blood pressure"
      },
      "valueQuantity": {
        "value": 44,
        "unit": "mmHg",
        "system": "http://unitsofmeasure.org",
        "code": "mm[Hg]"
      }
    }
  ]
}
```
