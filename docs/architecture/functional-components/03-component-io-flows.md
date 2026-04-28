# CMPDT — Per-Component Input & Output Flows

For each functional component this document answers:
- **What inputs does it need?** (from which system, service, or data store)
- **What outputs does it produce?** (to which system, service, or data store)
- **Does it depend on another CMPDT component?**

---

## 1. Store Request Management

**What it does:** Create, view, approve and track new IKEA store dimensioning requests.

### Inputs
| Input | Source System | Source Data |
|---|---|---|
| User identity & role | Azure AD (via MSAL) | JWT token — user email, role claim |
| User's role-based step actions | Request Mgmt API → Table Storage (`StepAction`) | Which workflow actions are available to this user |
| Organisation list | Request Mgmt API → Table Storage (`MasterDataConfigurations`) | List of IKEA organisations |
| Component / area tree | Request Mgmt API → Table Storage (`MasterDataConfigurations`) | CMP component hierarchy |
| Previous calculation results | Request Mgmt API → Cosmos DB (`Calculations`) | Cached output from last calculation run |
| Commercial area / max occupancy | Request Mgmt API → Cosmos DB (`Calculations`) | Derived calculation values |
| Uploaded files | Azure Blob Storage | Previously attached documents |

### Outputs
| Output | Target System | Target Data |
|---|---|---|
| New / updated store request | Request Mgmt API → Cosmos DB (`Requests`) | Full request document |
| Request status change | Request Mgmt API → Azure SQL (`Newstorerequest`, `StoreRequestsxStatus`) | Status transitions |
| Uploaded files | Azure Blob Storage | Attachments for the request |
| Email notification (status change) | Request Mgmt API → SendGrid | Triggered when request is approved / rejected |
| Archive flag | Request Mgmt API → Cosmos DB (`Requests`) + SQL | Marks request as archived |

### Dependencies on other CMPDT components
- Reads calculation results produced by the **Calculation Function** (Cosmos DB `Calculations` container).
- Archive is processed asynchronously by the **AutoArchive WebJob** and **Archive Email Notification**.

---

## 2. SDT Requests

**What it does:** Read-only view of requests migrated from the legacy Store Dimensioning Tool.

### Inputs
| Input | Source System | Source Data |
|---|---|---|
| User identity & role | Azure AD (via MSAL) | JWT token |
| SDT request documents | Request Mgmt API → Cosmos DB (`SDTRequests`) | Documents migrated from old SDT system |

### Outputs
| Output | Target System | Target Data |
|---|---|---|
| (Read-only) No writes in normal operation | — | — |

### Dependencies on other CMPDT components
- Source data (`SDTRequests` container) was populated once by the **SDT DB Migration** / **CMP Data Migration** tools.

---

## 3. CMP Simulation

**What it does:** Simulate Customer Meeting Point layout configurations and view cached calculation results.

### Inputs
| Input | Source System | Source Data |
|---|---|---|
| User identity | Azure AD | JWT token |
| Published CMP types | Request Mgmt API → Table Storage (`MasterDataConfigurations`) | `api/masterdata/customermeetingpoints/published` |
| CMP template definition | Request Mgmt API → Table Storage (`CMPTemplateConfigurations`) | `api/cmptemplate/cmptmpl/` |
| Component / area structure | Request Mgmt API → Table Storage (`MasterDataConfigurations`) | `api/admin/components/area` |
| Dynamic (user-defined) fields | Request Mgmt API → Table Storage (`CMPTemplateConfigurations`) | `api/cmptemplate/list/udf` |
| Component-subcomponent percentages | Request Mgmt API → Table Storage (`MasterDataConfigurations`) | `api/admin/componentsubcomponents` |
| Cached calculation results | Request Mgmt API → Cosmos DB (`Calculations`) | `api/calculation/cache/` |
| Country / requestor mapping | Request Mgmt API → Azure SQL (`RequestorxCountry`) | `api/requestorcountrymapping/countries/` |
| Room list | Request Mgmt API → Table Storage (`MasterDataConfigurations`) | `api/masterdata/room` |
| Interim calculated fields | Request Mgmt API → Table Storage (`CalculatedFieldData`) | `api/calculatedfield` |

### Outputs
| Output | Target System | Target Data |
|---|---|---|
| Calculation trigger | Request Mgmt API → Calculation Function (via Cosmos DB `Requests`) | `api/calculation/result` — submits params and retrieves result |
| New / updated output cache | Request Mgmt API → Cosmos DB (`Calculations`) | `api/calculation/cache/create`, `/update` |

### Dependencies on other CMPDT components
- Heavily dependent on **Calculation Function** — it triggers a calculation and reads the result.
- Reads master data managed by the **Master Data Administration** component.

---

## 4. Parking Simulation

**What it does:** Simulate required parking spaces for a store site based on visitor data.

### Inputs
| Input | Source System | Source Data |
|---|---|---|
| User identity | Azure AD | JWT token |
| User-entered parameters | Browser (form inputs) | Yearly visitors, % by car, group size, peak hours, etc. |
| StRtS Simulation Excel template | Azure Blob Storage | Pre-built Excel file `StRtS_Simulation.xlsx` used as output base |
| Previous calculation result | Request Mgmt API → Cosmos DB (`Calculations`) | `api/calculation/result` |

### Outputs
| Output | Target System | Target Data |
|---|---|---|
| Populated Excel report | User's browser (download) | Parking simulation output as `.xlsx` |

### Dependencies on other CMPDT components
- Uses the same Excel template stored in Blob Storage as the **StRtS Simulation**.
- No persistent write to any database — all output is sent directly to the browser.

---

## 5. StRtS Simulation

**What it does:** Store-to-Room-to-Space simulation — maps store space allocations across rooms and spaces. Users enter input data; the tool stores it and generates an Excel report.

> **Does StRtS take input from another system?**
> **Yes — Capacity Assessment feeds data directly into StRtS.**
> The Capacity Assessment component calls `api/strtssimulation/savestrtssimulation` to persist simulation records,
> and `api/strtssimulation/generateexceldata` to produce the Excel report.
> StRtS itself is both a standalone entry tool and the output endpoint for Capacity Assessment.

### Inputs
| Input | Source System | Source Data |
|---|---|---|
| User identity | Azure AD | JWT token |
| User-entered simulation data | Browser (form inputs) | Country, City, BU code, CMP format, FY, InputData (JSON), OutputData (JSON) |
| **Capacity Assessment output** | **Capacity Assessment component** (same SPA) | Calls `api/strtssimulation/savestrtssimulation` with calculated values |
| Existing saved BU codes | Request Mgmt API → Table Storage (`StRtsSimulation`) | `api/strtssimulation/listofsavedBucodes` |
| StRtS Excel template | Azure Blob Storage | Pre-built `StRtS_Simulation.xlsx` |
| Simulation insight data | Request Mgmt API → Cosmos DB (`Calculations`) / Table Storage | `api/CMPDTInsights/getinsightdata/` |
| Organisation list | Request Mgmt API → Table Storage (`MasterDataConfigurations`) | `api/masterdata/ORGANIZATION` |
| Countries list | Request Mgmt API → Azure SQL (`RequestorxCountry`) | `api/requestorcountrymapping/countries` |

### Outputs
| Output | Target System | Target Data |
|---|---|---|
| Saved simulation record | Request Mgmt API → Table Storage (`StRtsSimulation`) | Country, City, BU Code, CMPFormat, FY, InputData JSON, OutputData JSON |
| Populated Excel report | User's browser (download) | StRtS output as `.xlsx` with input + output tabs populated |

### Dependencies on other CMPDT components
- **Capacity Assessment** is the primary data feeder — it computes values and saves them via StRtS endpoints.
- Reads master data from **Master Data Administration**.
- Uses Excel template from Blob Storage (shared with Parking Simulation).

---

## 6. Capacity Assessment

**What it does:** Capacity planning tool — takes store parameters and calculates space/capacity outputs. It saves results into the StRtS Simulation store.

### Inputs
| Input | Source System | Source Data |
|---|---|---|
| User identity | Azure AD | JWT token |
| User-entered store parameters | Browser (form inputs) | Turnover, range data, sales method, room/space params |
| Countries list | Request Mgmt API → Azure SQL (`RequestorxCountry`) | `api/requestorcountrymapping/countries/` |
| Cities list | Request Mgmt API → Azure SQL (`RequestorxCountry`) | `api/requestorcountrymapping/cities/` |
| Existing saved BU codes | Request Mgmt API → Table Storage (`StRtsSimulation`) | `api/strtssimulation/listofsavedBucodes` |
| Calculation results | Request Mgmt API → Cosmos DB (`Calculations`) | `api/calculation/result` |

### Outputs
| Output | Target System | Target Data |
|---|---|---|
| Simulation record (capacity output) | Request Mgmt API → Table Storage (`StRtsSimulation`) | `api/strtssimulation/savestrtssimulation` |
| Populated Excel report | Request Mgmt API → Blob Storage → browser download | `api/strtssimulation/generateexceldata` |
| New city (if entered by user) | Request Mgmt API → Azure SQL (`RequestorxCountry`) | `api/RequestorCountryMapping/addnewcities/` |

### Dependencies on other CMPDT components
- **Outputs feed directly into StRtS Simulation** (same Table Storage table, same Excel generation endpoint).

---

## 7. Site Assessment Tool (SAT)

**What it does:** Questionnaire-driven feasibility assessment for a new IKEA site.

### Inputs
| Input | Source System | Source Data |
|---|---|---|
| User identity | Azure AD | JWT token |
| Questionnaire definitions | SAT API → Cosmos DB (`QuestionResponse`) | Questions with response options |
| Previous assessment records | SAT API → Cosmos DB (`Assessment`) | Previously saved assessments for this project |
| CMP types list | SAT API (master data) | Available CMP formats for assessment |
| Project list | SAT API (master data) | Existing SAT projects |
| Uploaded site documents | Azure Blob Storage | Site plans, documents |

### Outputs
| Output | Target System | Target Data |
|---|---|---|
| Assessment record | SAT API → Cosmos DB (`Assessment`) | Full questionnaire response document |
| Questionnaire responses | SAT API → Cosmos DB (`QuestionResponse`) | Individual question answers |
| Uploaded files | Azure Blob Storage | Site documents attached to assessment |

### Dependencies on other CMPDT components
- Fully independent from Request Management API at runtime.
- No data flows into or out of Cosmos DB `Requests` container.

---

## 8. CMP Dimensions / Reports

**What it does:** Generate dimensioning reports and side-by-side comparisons of store requests.

### Inputs
| Input | Source System | Source Data |
|---|---|---|
| User identity | Azure AD | JWT token |
| Dimensioning output data | Request Mgmt API → Azure SQL (`DimensioningData`) | Structured output from Calculation Function |
| Request metadata | Request Mgmt API → Cosmos DB (`Requests`) | Store request details |
| Calculation insights | Request Mgmt API → Cosmos DB (`Calculations`) | `api/CMPDTInsights/getinsightdata/` |

### Outputs
| Output | Target System | Target Data |
|---|---|---|
| Report / comparison view | Browser (rendered in SPA) | — |
| Excel export | Browser (download) | Excel file generated by ClosedXML on the API |

### Dependencies on other CMPDT components
- Consumes data produced by the **Calculation Function** (SQL `DimensioningData`, Cosmos `Calculations`).

---

## 9. Calculation Function (Background)

**What it does:** Executes store dimensioning calculations triggered by a store request.

### Inputs
| Input | Source System | Source Data |
|---|---|---|
| Request document | Cosmos DB (`Requests`) | Store request with CMP type, areas, parameters |
| Calculation formulas | Azure Table Storage (`CalculationFormulas`) | Formula definitions per CMP type |
| Parameter area data | Azure Table Storage (`ParameterAreaData`) | Area parameter coefficients |
| Split share data | Azure Table Storage (`SplitShareData`) | Space split/share percentages |
| Storage volume params | Azure Table Storage (`StorageVolumeSpaceParams`) | Volume/space parameters |
| Component definitions | `components.json` (embedded config) | Component metadata |

### Outputs
| Output | Target System | Target Data |
|---|---|---|
| Calculation results | Cosmos DB (`Calculations`) | Full calculation output document |
| Structured dimensioning data | Azure SQL (`DimensioningData`) | Tabular output for reporting |

### Dependencies on other CMPDT components
- Triggered by a document in Cosmos DB `Requests` (written by **Store Request Management**).
- Its output is consumed by **CMP Simulation**, **CMP Dimensions / Reports**, and **Capacity Assessment**.

---

## 10. AutoArchive WebJob (Background)

**What it does:** Runs on a schedule; marks old/completed requests as archived.

### Inputs
| Input | Source System | Source Data |
|---|---|---|
| All active requests | Cosmos DB (`Requests`) | Documents with status and last-modified date |

### Outputs
| Output | Target System | Target Data |
|---|---|---|
| Archive status update | Cosmos DB (`Requests`) | Sets archive flag on eligible documents |
| SQL status sync | Azure SQL (`Newstorerequest`, `StoreRequestsxStatus`) | Reflects archive state in SQL for reporting |

---

## 11. Archive Email Notification (Background)

**What it does:** Sends email alerts to request owners when their requests are archived.

### Inputs
| Input | Source System | Source Data |
|---|---|---|
| Newly archived requests | Cosmos DB (`Requests`) | Documents where archive flag was just set |
| Email template content | Azure Table Storage (`AutoEmailContent`) | Email body and subject templates |

### Outputs
| Output | Target System | Target Data |
|---|---|---|
| Archive notification emails | SendGrid → recipient inboxes | Email to request owner / stakeholders |

---

## 12. Master Data Administration

**What it does:** Admin UI to manage all reference / configuration data used by other components.

### Inputs
| Input | Source System | Source Data |
|---|---|---|
| User identity (admin role required) | Azure AD | JWT token |
| Existing configuration data | Request Mgmt API → Azure Table Storage | All 18 Table Storage tables |

### Outputs
| Output | Target System | Target Data |
|---|---|---|
| Updated master data | Request Mgmt API → Azure Table Storage | Templates, formulas, parameters, step actions, etc. |

### Dependencies on other CMPDT components
- All user-facing tools (**CMP Simulation**, **Parking Simulation**, **StRtS**, **Store Requests**) read data that this component writes.

---

## Summary: Cross-Component Data Dependencies

```
Master Data Admin
    │ writes Table Storage
    ▼
CMP Simulation ──triggers──▶ Calculation Function ──writes──▶ Cosmos Calculations
                                     │                               │
                                     ▼                               ▼
                               Azure SQL                    CMP Dimensions/Reports
                               (DimensioningData)           Capacity Assessment

Capacity Assessment ──saves──▶ StRtS Simulation
                                     │ reads/writes
                                     ▼
                               Table Storage (StRtsSimulation)
                               Azure Blob (Excel template)

Store Requests ──writes──▶ Cosmos Requests
                                │
                     ┌──────────┴──────────┐
                     ▼                     ▼
           AutoArchive WebJob    Calculation Function
                     │
                     ▼
           Archive Email Notification ──▶ SendGrid

SAT ──────────────────────────────▶ Cosmos QuestionResponse + Assessment
                                    (independent — no link to Requests)
```
