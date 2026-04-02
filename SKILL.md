---
name: enformion-api
description: Use when building HTTP endpoints, scripts, or integrations that call the Enformion/EnformionGO API for people search, contact enrichment, identity verification, business lookup, property records, court records, or data alerts. Use when user mentions Enformion, EnformionGO, galaxy-ap-name, or DevAPI search types.
---

# Enformion API Reference

## Overview

Enformion (EnformionGO) is a data enrichment and people search API. All endpoints are **POST** requests authenticated via custom headers. This skill is the complete reference for building HTTP endpoints against every Enformion API.

## Authentication

Every request requires these headers:

```
galaxy-ap-name: {Access Profile Name}
galaxy-ap-password: {Access Profile Password}
galaxy-search-type: {endpoint-specific value}
```

Optional headers:
- `galaxy-client-session-id` — for request logging
- `galaxy-client-type` — required for JavaScript clients

Credentials are obtained from https://api.enformion.com (Keys tab).

## Base URL

```
https://devapi.enformion.com
```

## Standard Response Envelope

All responses share this structure:

```json
{
  "pagination": {
    "currentPageNumber": 1,
    "resultsPerPage": 10,
    "totalPages": 1,
    "totalResults": 0
  },
  "totalRequestExecutionTimeMs": 888,
  "requestType": "...",
  "isError": false,
  "error": {
    "inputErrors": [],
    "warnings": []
  }
}
```

Status codes: **200** (success), **400** (bad request).

## Quick Reference — All Endpoints

See [endpoints-reference.md](endpoints-reference.md) for complete request/response schemas for every endpoint.

| Category | Endpoint | Path | galaxy-search-type | Input |
|----------|----------|------|--------------------|-------|
| **Dev APIs** | Contact Enrich | `/Contact/Enrich` | `DevAPIContactEnrich` | Name+Phone/Address/Email (min 2) |
| | Contact Enrich Plus | `/Contact/EnrichPlus` | `DevAPIContactEnrichPlus` | Same as above + 15 consumer insights |
| | Caller ID | `/Phone/Enrich` | `DevAPICallerID` | Phone |
| | Caller ID Plus | `/Phone/EnrichPlus` | `DevAPICallerIDPlus` | Phone + consumer insights |
| | Email ID | `/Email/Enrich` | `DevAPIEmailID` | Email |
| | Email ID Enrich Plus | `/Email/EnrichPlus` | `DevAPIEmailIDPlus` | Email + consumer insights |
| | Contact ID | `/Contact/Id` | `DevAPIContactID` | PersonId |
| | Contact ID Plus | `/Contact/IdPlus` | `DevAPIContactIDPlus` | PersonId + consumer insights |
| | Address ID | `/Address/Id` | `DevAPIAddressID` | Address (top 6 people) |
| | Address ID Plus | `/Address/IdPlus` | `DevAPIAddressIDPlus` | Address + consumer insights |
| | Address AutoComplete | `/Address/AutoComplete` | `DevAPIAddressAutoComplete` | Partial address string |
| **ELeadVerify** | ELeadVerify | `/eIDV/eLeadVerify` | `IdvAuthPerson` | Name/SSN/Phone/Email (min 1) |
| **People Data** | Person Search | `/PersonSearch` | `Person` / `Teaser` / `ReversePhonePerson` / `ReversePhonePersonTeaser` | Name/Address/DOB/Phone |
| | ID Verification | `/Identity/Verify_Id` | `DevAPIIDVerification` | SSN/Name/Phone/Address/Email (min 2) |
| | Census Search | `/CensusSearch` | `Census` | Name, CensusDecades[], Addresses[] |
| | Debt Search V2 (PRO) | `/DebtSearch/V2` | `DebtV2` | Name/Address, debtType filter |
| | Divorce Search | `/DivorceSearch` | `Divorce` | Name/Spouse/Date/Location |
| | Marriage Search (PRO) | `/MarriageSearch` | `Marriage` | Name/Spouse/Date/Location |
| | Reverse Phone | `/ReversePhone` | `ReversePhone` | Phone |
| | LinkedIn ID | `/LinkedinId/Search` | `LinkedinID` | profileURL |
| **Business Data** | Business Search | `/BusinessSearch` | `BusinessV2` | businessName/addressLine2 |
| | Domain Search | `/Domain/Search` | `Domain` | FreeFormSearch or structured |
| | Workplace Search | `/Workplace/Search` | `Workplace` | BusinessName/Person/TahoeId |
| | Business ID | `/BusinessSearch` | `BusinessV2` | businessName/addressLine2 |
| | Drilldown: States | `/WorkplaceSearch/GetStates` | `Workplace` | `{}` |
| | Drilldown: Cities | `/WorkplaceSearch/GetCities` | `Workplace` | State |
| | Drilldown: Industries | `/WorkplaceSearch/GetIndustries` | `Workplace` | Region params |
| | Drilldown: Levels | `/WorkplaceSearch/GetLevels` | `Workplace` | Region params |
| | Drilldown: Departments | `/WorkplaceSearch/GetDepartments` | `Workplace` | Region params |
| | Drilldown: Job Titles | `/WorkplaceSearch/GetJobTitles` | `Workplace` | Region params |
| **Property Data** | Property Search V2 | `/Property/Search` | `PropertyV2` | Name/Address |
| **Court Records** | Criminal Search V2 (PRO) | `/CriminalSearch/V2` | `CriminalV2` | Name/DOB/Location, CategoryTypes |
| | Eviction Search (PRO) | `/EvictionSearch` | `Eviction` | BusinessName/Name |
| | Pre-Foreclosure (PRO) | `/ForeclosureV2Search` | `ForeclosureV2Search` | BusinessName/Name |
| **Asset Data** | OFAC Search (PRO) | `/ofac-search` | `Ofac` | EntityName/PersonName |
| | Vehicle Ownership (PRO) | `/VehicleRegistration` | `VehicleRegistrationSearch` | Vin/State |
| **License Data** | DEA Search (PRO) | `/Dea/Search` | `Dea` | Name/BusinessName/License |
| | Professional License (PRO) | `/Professional/License` | `ProLicense` | Name/BusinessName/License |
| **Data Alerts** | Add Subscription | (alerts endpoint) | `DataAlertsAddSubscription` | clientId, tahoeIds[], alertType |
| | Get Subscription | (alerts endpoint) | `DataAlertsGetSubscription` | clientId, tahoeIds[] |
| | Remove Subscription | (alerts endpoint) | `DataAlertsRemoveSubscription` | clientId, tahoeIds[] |
| | Get Alert | (alerts endpoint) | `DataAlertsGetAlert` | clientId, tahoeIds[], sinceDate |
| | Count Alert | (alerts endpoint) | `DataAlertsCountAlert` | clientId, tahoeIds[], sinceDate |

## "Plus" Endpoints — Extra Fields

All "Plus" variants return the same base data **plus**:
- `personId` — unique Enformion person identifier
- `partialDob` — partial date of birth
- Top 6 **associates** (name, age, personId)
- Enhanced **address** details (propertyId, lat/long, owner occupancy)
- **15 consumer insight fields**: estimatedIncome, numberOfChildren, maritalStatus, occupationGroup, occupation, education, businessOwner, gender, netWorth, estimatedCurrentHomeValue, creditRating, ethnicity, ethnicGroup, language

## Common Mistakes

- **Missing minimum inputs**: Contact Enrich needs at least 2 of: Name, Phone, Address, Email. ID Verification needs at least 2 of: SSN, Name, Phone, Address, Email.
- **Wrong galaxy-search-type**: Each endpoint has its own specific value. Using the wrong one returns errors.
- **Date format**: Use `MM/DD/YYYY` for DOB fields.
- **Phone format**: Use `(###) ###-####` or `###-###-####`.
- **PRO endpoints**: Debt, Criminal, Eviction, Pre-Foreclosure, OFAC, Vehicle, DEA, Professional License, and Marriage require a Pro Account.

## Implementation Pattern

```python
import requests

BASE_URL = "https://devapi.enformion.com"

def enformion_request(path, search_type, payload, ap_name, ap_password):
    headers = {
        "galaxy-ap-name": ap_name,
        "galaxy-ap-password": ap_password,
        "galaxy-search-type": search_type,
        "Content-Type": "application/json"
    }
    resp = requests.post(f"{BASE_URL}{path}", json=payload, headers=headers)
    resp.raise_for_status()
    return resp.json()

# Example: Contact Enrichment
result = enformion_request(
    "/Contact/Enrich",
    "DevAPIContactEnrich",
    {
        "FirstName": "John",
        "LastName": "Smith",
        "Phone": "(555) 555-5555"
    },
    ap_name="YOUR_AP_NAME",
    ap_password="YOUR_AP_PASSWORD"
)
```
