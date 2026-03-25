# SAP Business ByDesign SOAP Integration -- Lessons Learned

Practical guidance for integrating with SAP ByD via SOAP, distilled from building a working time recording client against a live tenant.

## 1. elementFormDefault -- The Silent Killer

**The single most important thing to know.**

ByD WSDLs do NOT set `elementFormDefault="qualified"`. This means:

- **Only the root element** of each SOAP operation gets a namespace prefix (e.g., `glob:`)
- **All child elements must be UNQUALIFIED** -- no namespace prefix at all
- Getting this wrong causes ByD to **silently ignore** your filter parameters and return unfiltered results (or empty results), with no error

```xml
<!-- CORRECT: only root element has glob: prefix -->
<glob:ActualEmployeeTimeByElementsQuery_sync xmlns:glob="http://sap.com/xi/SAPGlobal20/Global">
  <ActualEmployeeTimeSelectionByElements>
    <SelectionByEmployeeID>
      <InclusionExclusionCode>I</InclusionExclusionCode>
      <IntervalBoundaryTypeCode>1</IntervalBoundaryTypeCode>
      <LowerBoundaryEmployeeID>60004</LowerBoundaryEmployeeID>
    </SelectionByEmployeeID>
  </ActualEmployeeTimeSelectionByElements>
</glob:ActualEmployeeTimeByElementsQuery_sync>
```

```xml
<!-- WRONG: ByD silently ignores all filters -->
<glob:ActualEmployeeTimeByElementsQuery_sync xmlns:glob="...">
  <glob:ActualEmployeeTimeSelectionByElements>
    <glob:SelectionByEmployeeID>
      ...
```

Most SOAP toolkits default to qualified elements. If you use code generation, check the generated XML carefully.

## 2. Namespaces

Only one namespace matters for the SOAP body:

| Prefix | URI | Used for |
|--------|-----|----------|
| glob | `http://sap.com/xi/SAPGlobal20/Global` | Root operation elements |

The WSDLs reference `TLM` and `GDT` namespaces in type definitions, but since child elements are unqualified, you never need these in the actual SOAP messages.

## 3. Endpoint URLs

```
https://{tenant}.businessbydesign.cloud.sap/sap/bc/srt/scs/sap/{service}?sap-vhost={tenant}.businessbydesign.cloud.sap
```

- Domain is `businessbydesign.cloud.sap` (not `sapbydesign.com`)
- The `sap-vhost` query parameter is required
- Authentication: Basic Auth

### Time Administration Services

| Service | Path | SOAPAction |
|---------|------|------------|
| Manage | `manageemployeetimein` | `…/ManageEmployeeTimeIn/MaintainActualEmployeeTimeBundleRequest` |
| Query | `queryemployeetimein` | `…/QueryEmployeeTimeIn/FindActualEmployeeTimeByElementsRequest` |

Setup: Application and User Management > Communication Arrangements > Time Administration Integration scenario.

## 4. ItemTypeCode Requires Country Prefix

Time entry type codes must include the country prefix:

| Code | Meaning |
|------|---------|
| `DE0010` | Normalarbeitszeit (standard working time) |
| `DE0031` | Urlaub (vacation/leave) |

Using bare codes like `10` results in: *"Enter a valid activity 10"*. The `DE` prefix is for Germany -- other country localizations use different prefixes.

## 5. Query Response Quirks

### No Duration Element
The query response does **not** return a `<Duration>` element. You must calculate duration from `TimePeriod/StartTime` and `TimePeriod/EndTime`:

```
duration = (EndTime - StartTime) in minutes / 60.0
```

### Vacation Entries Have No TimePeriod
Entries with type `DE0031` (vacation) only have `DatePeriod` (start/end date), no `TimePeriod`. Handle this gracefully.

### Incomplete Entries
Some entries may have `StartTime` but no `EndTime` (e.g., currently running timers). Default duration to 0 for these.

## 6. Query Filter Patterns

### Single Value (employee)
```xml
<SelectionByEmployeeID>
  <InclusionExclusionCode>I</InclusionExclusionCode>
  <IntervalBoundaryTypeCode>1</IntervalBoundaryTypeCode>
  <LowerBoundaryEmployeeID>60004</LowerBoundaryEmployeeID>
</SelectionByEmployeeID>
```

### Range (date)
```xml
<SelectionByDate>
  <InclusionExclusionCode>I</InclusionExclusionCode>
  <IntervalBoundaryTypeCode>3</IntervalBoundaryTypeCode>
  <LowerBoundaryDate>2025-03-17</LowerBoundaryDate>
  <UpperBoundaryDate>2025-03-21</UpperBoundaryDate>
</SelectionByDate>
```

- `IntervalBoundaryTypeCode=1` -- single value (uses LowerBoundary only)
- `IntervalBoundaryTypeCode=3` -- between/range (uses both boundaries)
- `InclusionExclusionCode=I` -- include

## 7. Create (MaintainBundle) Operation

```xml
<glob:ActualEmployeeTimeBundleMaintainRequest_sync xmlns:glob="...">
  <BasicMessageHeader/>
  <ActualEmployeeTime actionCode="01">
    <EmployeeID>60004</EmployeeID>
    <ItemTypeCode>DE0010</ItemTypeCode>
    <DatePeriod>
      <StartDate>2025-03-25</StartDate>
      <EndDate>2025-03-25</EndDate>
    </DatePeriod>
    <TimePeriod>
      <StartTime>08:30:00</StartTime>
      <EndTime>12:00:00</EndTime>
    </TimePeriod>
    <Duration>PT3H30M0S</Duration>
  </ActualEmployeeTime>
</glob:ActualEmployeeTimeBundleMaintainRequest_sync>
```

- `actionCode="01"` for create
- Duration format: ISO 8601 (`PT8H0M0S`)
- Time format: `HH:MM:SS` (include seconds)
- No Release/Submit operation in the WSDL -- approval is done in the ByD UI

## 8. SOAP Envelope

Keep it minimal. No extra namespace declarations needed:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
  <soapenv:Header/>
  <soapenv:Body>
    <!-- operation element here -->
  </soapenv:Body>
</soapenv:Envelope>
```

## 9. Debugging Tips

- Use `-verbose` / `-dry-run` flags to inspect the exact XML being sent
- When filters seem to be ignored, the problem is almost always namespace qualification
- ByD returns HTTP 200 even for many error conditions -- always check the response body
- `ReturnedQueryHitsNumberValue` in query responses tells you how many results matched
- Compare your XML character-by-character against a working Postman/SoapUI request

## 10. WSDL Handling

- SAP WSDLs are proprietary -- do not redistribute them in public repositories
- Download from: ByD tenant > Application and User Management > Communication Arrangements > select scenario > Edit > Download WSDL
- The WSDLs are useful for understanding the schema but not required at runtime if you hand-craft the XML
