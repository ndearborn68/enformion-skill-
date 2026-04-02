# Enformion API — Complete Endpoint Reference

All endpoints: `POST` to `https://devapi.enformion.com{path}`

## 1. DEV APIs

### Contact Enrichment
`/Contact/Enrich` | `DevAPIContactEnrich` | Min 2 of: Name, Phone, Address, Email
Request: FirstName, MiddleName, LastName, Dob (MM/DD/YYYY), Age, Address {addressLine1, addressLine2}, Phone, Email
Response: person {personId, name, age, partialDob, addresses[], phones[], emails[], relatives[]}, identityScore

### Contact Enrich Plus
`/Contact/EnrichPlus` | `DevAPIContactEnrichPlus` | Same input as Contact Enrich
Extra: associates[], address propertyId/lat/long/ownerOccupancy, 15 consumer insights (estimatedIncome, numberOfChildren, maritalStatus, occupationGroup, occupation, education, businessOwner, gender, netWorth, estimatedCurrentHomeValue, creditRating, ethnicity, ethnicGroup, language)

### Caller ID
`/Phone/Enrich` | `DevAPICallerID` | Input: Phone
Response: person {name, age, address, email, phone {phoneNumber, type, isConnected, dates}}

### Caller ID Plus
`/Phone/EnrichPlus` | `DevAPICallerIDPlus` | Same input + Plus enrichment

### Email ID
`/Email/Enrich` | `DevAPIEmailID` | Input: Email
Response: person {personId, name, age, address, phone}

### Email ID Enrich Plus
`/Email/EnrichPlus` | `DevAPIEmailIDPlus` | Same input + Plus enrichment

### Contact ID
`/Contact/Id` | `DevAPIContactID` | Input: personId
Response: person {name, age, addresses[], phones[], emails[]}

### Contact ID Plus
`/Contact/IdPlus` | `DevAPIContactIDPlus` | Input: PersonId + Plus enrichment

### Address ID
`/Address/Id` | `DevAPIAddressID` | Input: addressLine1, addressLine2
Response: persons[] (top 6) with personId, name, age, partialDob

### Address ID Plus
`/Address/IdPlus` | `DevAPIAddressIDPlus` | Same input + Plus enrichment

### Address AutoComplete
`/Address/AutoComplete` | `DevAPIAddressAutoComplete` | Input: {Input: "partial address"}
Response: suggestions[] {id, fullAddress, addressLine1/2, houseNumber, streetName, streetType, city, state, stateName, zipCode, zip4, latitude}

## 2. ELeadVerify
`/eIDV/eLeadVerify` | `IdvAuthPerson` | Min 1 of: SSN, Name, Phone, Email
Request: FirstName, LastName, MiddleName, Dob, AddressLine1, AddressLine2, City, State, Zip, Email, Phone
Response: matches[] {tahoeId, calculatedAge, matchScore (0-100), scoreDescriptions[], scoreCategory, categoryDescription}

## 3. PEOPLE DATA

### Person Search
`/PersonSearch` | `Person` | `Teaser` | `ReversePhonePerson` | `ReversePhonePersonTeaser`
Request: FirstName, MiddleName, LastName, Dob, Addresses[], Page, ResultsPerPage
Includes: MergedNames, AKAs, Addresses, PhoneNumbers, EmailAddresses, DateOfDeath, DateOfBirth, DeathRecords, WorkplaceSummary, RelativesSummary, AssociatesSummary, NeighborSummary, Indicators
Filters: DisableFirstNameSynonymMatching, DisableSmartSearch, IncludeEmptyFirstNameResults, IncludeSevenDigitPhoneNumbers, IncludeLowQualityAddresses, IncludeLatestRecordsOnly, EnableRemoveSingleCharNames, EnableExactFirstNameMatch, EnableExactLastNameMatch, DisableNoDobs
Indicators: HasBankruptcyRecords, HasBusinessRecords, HasDivorceRecords, HasDomainsRecords, HasEvictionsRecords, HasFeinRecords, HasForeclosuresRecords, HasJudgmentRecords, HasLienRecords, HasMarriageRecords, HasProfessionalLicenseRecords, HasPropertyRecords, HasVehicleRegistrationsRecords, HasWorkplaceRecords, HasDeaRecords

### ID Verification
`/Identity/Verify_Id` | `DevAPIIDVerification` | Min 2 of: SSN, Name, Phone, Address, Email
Request: SSN, Last4SSN, FirstName, MiddleName, LastName, Dob, Age, Address {addressLine1, addressLine2}, PhoneNumber, Email
Response: verifiedPeople[] {identityScore (0-100), tahoeId, field matchTypeCode (Match|Mismatch|NA)}, fraudAlerts[], identityVerified

### Census Search
`/CensusSearch` | `Census`
Request: FirstName, LastName, CensusDecades [1930, 1940], Addresses [{County, State}], Relatives[], Page, ResultsPerPage
Response: censusRecords[] {censusId, censusYear, firstName, lastName, gender, addressInfo}

### Debt Search V2 (PRO)
`/DebtSearch/V2` | `DebtV2`
Request: FirstName, LastName, AddressLine2 (state), DebtType (0=All, 1=Bankruptcies, 2=Liens, 3=Judgments), Page, ResultsPerPage

### Divorce Search
`/DivorceSearch` | `Divorce` | Coverage: CO, FL, NV, TX
Request: FirstName, LastName, MaidenName, SpouseFirstName, SpouseLastName, MarriageDate, DivorceDate, City, County, State, PosiedonIds[], TahoeId, Page, ResultsPerPage

### Marriage Search (PRO)
`/MarriageSearch` | `Marriage` | Coverage: CA, CO, CT, FL, IL, IA, KY, NV, OH, TX, UT, WV
Request: Same as Divorce Search

### Reverse Phone Search
`/ReversePhone` | `ReversePhone`
Request: Phone, Page, ResultsPerPage

### LinkedIn ID
`/LinkedinId/Search` | `LinkedinID`
Request: profileURL, Page, ResultsPerPage

## 4. BUSINESS DATA

### Business Search
`/BusinessSearch` | `BusinessV2`
Request: businessName, addressLine2, page, resultsPerPage

### Domain Search
`/Domain/Search` | `Domain`
Request: FreeFormSearch OR TahoeId OR structured (BusinessName, FirstName, LastName, City, State, Zip)
Supports Includes and FilterOptions

### Workplace Search
`/Workplace/Search` | `Workplace`
Request: BusinessName OR person fields (FirstName, LastName, JobTitle, Industry, Level) OR TahoeId OR WorkplaceSearchId

### Drilldown Endpoints (all search type `Workplace`)
`/WorkplaceSearch/GetStates` | `/WorkplaceSearch/GetCities` | `/WorkplaceSearch/GetIndustries` | `/WorkplaceSearch/GetLevels` | `/WorkplaceSearch/GetDepartments` | `/WorkplaceSearch/GetJobTitles`

## 5. PROPERTY DATA
`/Property/Search` | `PropertyV2`
Request: FirstName, LastName, AddressLine1, AddressLine2, Page, ResultsPerPage

## 6. COURT RECORDS

### Criminal Search V2 (PRO)
`/CriminalSearch/V2` | `CriminalV2`
Request: FirstName, LastName, Dob, OffenseCity/County/State, PersonCity/State, CategoryTypes (ALL/ARR/CRI/TRA/WAR/SEX), Page, ResultsPerPage

### Eviction Search (PRO)
`/EvictionSearch` | `Eviction`
Request: BusinessName, Includes, Page, ResultsPerPage

### Pre-Foreclosure (PRO)
`/ForeclosureV2Search` | `ForeclosureV2Search`
Request: BusinessName, Includes, Page, ResultsPerPage

## 7. ASSET DATA

### OFAC Search (PRO)
`/ofac-search` | `Ofac`
Request: EntityName, PersonName, Page, ResultsPerPage. Optional Includes: SocialSecurityNumbers, DatabaseQueryInfo, ExecutionTimeInfo

### Vehicle Ownership (PRO)
`/VehicleRegistration` | `VehicleRegistrationSearch`
Request: Vin, Addressline2 (state), Page, ResultsPerPage

## 8. LICENSE DATA

### DEA Search (PRO)
`/Dea/Search` | `Dea`
Request: BusinessName, TahoeId, PoseidonIds[], FirstName, LastName, LicenseType, LicenseNumber, City, State, ZipCode, Page, ResultsPerPage

### Professional License (PRO)
`/Professional/License` | `ProLicense`
Request: Same as DEA Search

## 9. DATA ALERTS

| Operation | Search Type |
|-----------|------------|
| Add Subscription | `DataAlertsAddSubscription` |
| Get Subscription | `DataAlertsGetSubscription` |
| Remove Subscription | `DataAlertsRemoveSubscription` |
| Get Alert | `DataAlertsGetAlert` |
| Count Alert | `DataAlertsCountAlert` |

All use: clientId (UUID), subClientId, alertType (e.g. "NewBestPublicAddress"), tahoeIds[]. Get/Count also support sinceDate. Default 1000 results/page.
