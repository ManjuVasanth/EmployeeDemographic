# EmployeeDemographic

Workday integration and orchestration project (`EmployeeDemographicV2`) for retrieving and processing employee demographic data.

## Overview

The **EmployeeDemographic** repository contains the Workday Orchestrate definition and application metadata for an outbound integration (`EmployeeDemographicV2`). It automates the extraction of employee demographic records from Workday via Report-as-a-Service (RaaS), formats the resulting dataset into a standardized CSV file (`employee_demographic.csv`), and securely stores the deliverable within Workday Integration Event storage.

---

## Architecture & Components

### Project Directory Structure
```
EmployeeDemographic/
└── employeedemographicv2/
    ├── appManifest.json             # Application manifest & reference configuration
    └── orchestration/
        └── EmployeeDemographicV2.orchestration  # Workday Orchestrate workflow JSON definition
```

### Component Breakdown
* **`appManifest.json`**: Application registration file containing unique manifest metadata:
  * **Application Name**: `EmployeeDemographicV2`
  * **Reference ID**: `employeedemographicv2_ctxnqw`
  * **App ID**: `5a22570420c3f96fd6dcc964068118ba`
* **`EmployeeDemographicV2.orchestration`**: Flow specification (version `3.7.0`) defined for the Workday Integration Framework orchestrator engine.

---

## Orchestration Workflow (`EmployeeDemographicV2`)

The integration follows a structured pipeline executed as an outbound orchestration:

```
[Start Trigger] ➔ [Log Start] ➔ [Fetch RaaS Report] ➔ [Log Row Count] ➔ [Map & Format CSV] ➔ [Store Output Document] ➔ [Finish]
```

### Workflow Steps
1. **Integration Trigger (`StartIntegrationFrameworkTrigger`)**:
   * Accepts trigger from Workday Integration Framework event.
2. **Start Notification (`started`)**:
   * Logs an `INFO` message indicating execution start: *"Employee Demographic started."*
3. **Fetch Report (`fetchReport`)**:
   * Sends a REST RaaS request to Workday utilizing default tenant credentials (`_DEFAULT_WORKDAY_CREDENTIAL`).
   * Expects a JSON response containing an array of employee records under `$.Report_Entry`.
4. **Debug Summary (`debugCount`)**:
   * Evaluates the item count of `$.Report_Entry` and logs execution details.
5. **Data Transformation & Aggregation (`aggregateRows`)**:
   * Iterates through each record in `$.Report_Entry[*]`.
   * Maps extracted fields (e.g., `Employee ID`, `Legal First Name`, `Legal Last Name`, `Work Email`).
   * Folds values into a formatted CSV structure with standard row headers.
6. **Document Deliverable (`StoreDocument`)**:
   * Generates `employee_demographic.csv`.
   * Attaches the file directly to the Integration Event with a 7-day storage retention (`P7D`).
7. **Completion**:
   * Logs completion status for audit and monitoring.

---

## Setup & Configuration

### Prerequisites
* Workday Tenant with Orchestrate / Integration Framework enabled.
* Configured Workday API Credentials (`_DEFAULT_WORKDAY_CREDENTIAL`) with access to worker demographic data and custom reports.
* A published Workday Custom Report configured as Report-as-a-Service (RaaS) with JSON output enabled.

### Deployment & Configuration
1. **Import Project**: Deploy the `employeedemographicv2` folder into your Workday Orchestrate environment / Studio project workspace.
2. **Credential Binding**: Verify that `_DEFAULT_WORKDAY_CREDENTIAL` is correctly mapped in your environment parameters.
3. **Report Mapping**: Ensure the RaaS report output JSON schema matches the expected attributes (`employeeId`, `legalFirstName`, `legalLastName`, `workEmail`).

---

## Testing & Execution

1. **Launch Integration**:
   * Navigate to Workday **View Integration System** or **Integration Console**.
   * Select **EmployeeDemographicV2** and click **Launch Integration**.
2. **Verify Output**:
   * Check the **Integration Event Details** for log messages (*"Employee Demographic started."* and row count summaries).
3. **Download Deliverable**:
   * Under the **Output Deliverables** section of the completed Integration Event, download `employee_demographic.csv` and inspect the formatted demographic records.
