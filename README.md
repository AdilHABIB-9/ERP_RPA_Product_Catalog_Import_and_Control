# UiPath_Odoo_CatalogSync
### Automated ERP Product Catalog Import, Validation & Synchronization with UiPath and Odoo 18

<p align="center">
  <img src="https://img.shields.io/badge/UiPath-RPA-FA4616?style=for-the-badge&logo=uipath&logoColor=white" />
  <img src="https://img.shields.io/badge/Odoo-18.0-714B67?style=for-the-badge&logo=odoo&logoColor=white" />
  <img src="https://img.shields.io/badge/VB.NET-Windows-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/JSON--RPC-API-005571?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
</p>

---

## 📌 Project Overview

**UiPath_Odoo_CatalogSync** is a modular Robotic Process Automation (RPA) solution designed to automate product catalog imports, validation, and synchronization between Microsoft Excel and Odoo 18 ERP.

Manual product catalog imports can be time-consuming and error-prone. Incorrect references, invalid prices, duplicated records, and uncontrolled updates can compromise ERP data integrity and create unnecessary operational risks.

This project addresses these challenges through an automated pipeline developed with **UiPath Studio and VB.NET**, communicating with Odoo exclusively through its official **JSON-RPC 2.0 HTTP API**.

The automation reads product information from Excel, validates each record, searches the Odoo product catalog, determines the appropriate synchronization operation, and generates structured Excel reports and execution logs.

The architecture emphasizes modularity, controlled ERP operations, fault isolation, traceability, and automated CI validation.

### 🎯 Main Objectives

- Automate product catalog ingestion from Excel.
- Validate product references, names, and prices before synchronization.
- Detect duplicate and ambiguous product references.
- Create new products and update existing records through Odoo JSON-RPC.
- Prevent unnecessary updates through idempotent processing.
- Protect inventory quantities by excluding stock fields from synchronization payloads.
- Generate detailed Excel reports and UTC execution logs.
- Support collaborative development through Git forks, pull requests, and GitHub Actions.

---

## 🏗️ System Architecture

The solution is organized into two independent engineering layers connected through clearly defined workflow arguments and a Git-based collaboration process.

| Layer | Responsibilities |
|---|---|
| Track A – Data Processing | Excel ingestion, schema validation, row-level business rules, reporting, audit logging, and orchestration |
| Track B – ERP Integration | Odoo authentication, JSON-RPC communication, product search, create/update operations, Docker infrastructure, and CI/CD |

### Architecture Diagram

```mermaid
flowchart TD
    A["Excel Product Catalog"] --> B["UiPath: Data Ingestion"]
    B --> C["Schema & Row Validation"]
    C --> D{"Valid Record?"}

    D -->|No| E["Reject & Audit"]
    D -->|Yes| F["Odoo JSON-RPC Authentication"]

    F --> G["Search product.product"]
    G --> H{"Match Count"}

    H -->|0| I["Create Product"]
    H -->|1| J{"Product Changed?"}
    H -->|More than 1| K["Reject Ambiguous Reference"]

    J -->|Yes| L["Update Product"]
    J -->|No| M["UNCHANGED"]

    I --> N["Processing Results"]
    L --> N
    M --> N
    K --> N
    E --> N

    N --> O["Excel Details & Summary"]
    N --> P["UTC Audit Log"]
```

### End-to-End Processing

1. **Input ingestion:** UiPath reads the Excel product catalog and runtime configuration.
2. **Validation:** Each row is checked against the required business rules.
3. **Authentication:** The robot authenticates against Odoo using JSON-RPC.
4. **Product lookup:** The robot searches the `product.product` model using `default_code`.
5. **Synchronization:** The system determines whether to create, update, skip, or reject the record.
6. **Reporting:** Processing results are collected into a structured DataTable.
7. **Audit:** Execution details are recorded in timestamped UTC logs.

---

## ⚙️ Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| RPA Platform | UiPath Studio | Workflow orchestration and automation |
| Programming Language | VB.NET | Workflow expressions and business logic |
| Framework | Windows Target Framework | UiPath project execution |
| Type Safety | Option Strict On | Strict type checking and explicit conversions |
| ERP Platform | Odoo 18 | Target ERP system |
| ERP Model | `product.product` | Product record management |
| Communication | JSON-RPC 2.0 | ERP API integration |
| HTTP Activities | UiPath.WebAPI.Activities | HTTP POST requests |
| Excel Processing | UiPath.Excel.Activities | Headless Excel ingestion and reporting |
| JSON Processing | Newtonsoft.Json / System.Text.Json | JSON serialization and deserialization |
| Database | PostgreSQL 15 | Odoo persistence |
| Infrastructure | Docker Compose | Local development environment |
| Database Administration | pgAdmin | Database inspection and administration |
| Version Control | Git & GitHub | Collaborative development |
| CI/CD | GitHub Actions | Automated validation and integration checks |

---

## 🔌 Odoo 18 Integration

### Communication Architecture

The project communicates with Odoo through its official JSON-RPC endpoint:

```text
POST http://localhost:8069/jsonrpc
Content-Type: application/json
```

All ERP authentication, product searches, and product modifications are performed through JSON-RPC.

**Direct SQL writes are deliberately excluded.**

This ensures that product operations are handled through Odoo's application-level API rather than bypassing its business logic.

### Authentication

The robot authenticates using the JSON-RPC `common.login` method.

```json
{
  "jsonrpc": "2.0",
  "method": "call",
  "params": {
    "service": "common",
    "method": "login",
    "args": [
      "DATABASE",
      "USERNAME",
      "PASSWORD"
    ]
  },
  "id": 1
}
```

The returned integer UID is used for subsequent authenticated operations.

### Product Search

The robot uses `execute_kw` with `search_read` to search for products by their internal reference.

**Target model:**

```text
product.product
```

**Search field:**

```text
default_code
```

**Retrieved fields:**

- `id`
- `name`
- `default_code`
- `list_price`

The search result determines the next synchronization operation.

### Product Synchronization

The implementation supports four business outcomes:

| Condition | Action | Result |
|---|---|---|
| No matching product | JSON-RPC `create` | `CREATED` |
| One matching product with changed values | JSON-RPC `write` | `UPDATED` |
| One matching product with identical values | Skip write request | `UNCHANGED` |
| Multiple matching products | Reject the operation | `REJECTED_AMBIGUOUS` |

Price comparisons use a floating-point tolerance:

```vb
Math.Abs(in_CurrentPrice - in_NewPrice) < 0.0001
```

This avoids unnecessary updates caused by floating-point precision differences.

### Inventory Protection

A critical design decision is that the automation never directly modifies inventory quantities.

The synchronization payload is restricted to:

```text
default_code
name
list_price
```

Fields such as `qty_available` are excluded from create and update operations.

This protects existing inventory information from accidental modification during catalog synchronization.

---

## 🛡️ Business Rules & Validation

The automation applies validation before making any product modification in Odoo.

| Validation | Condition | Expected Behavior |
|---|---|---|
| Missing reference | Empty `default_code` | Reject |
| Missing product name | Empty `name` | Reject |
| Invalid price | `list_price < 0` | Reject |
| Duplicate reference | Reference already processed in the input file | Reject |
| Ambiguous ERP reference | More than one Odoo match | Reject |
| New product | No matching ERP record | Create |
| Existing unchanged product | Same name and price | Skip update |
| Existing modified product | Different name or price | Update |

Duplicate detection uses:

```vb
HashSet(Of String)(StringComparer.OrdinalIgnoreCase)
```

This provides case-insensitive reference checking within the imported catalog.

Invalid records are logged and isolated so that one rejected product does not interrupt the entire batch.

---

## 📂 Project Structure

```text
UiPath_Odoo_CatalogSync/
│
├── .github/
│   └── workflows/
│       └── ci-validate.yml
│
├── Data/
│   ├── Config.template.json
│   ├── Config.json
│   │
│   ├── Input/
│   │   └── catalogue_produits.xlsx
│   │
│   └── Output/
│       ├── Resultats_Traitement.xlsx
│       └── execution_log.txt
│
├── Workflows/
│   ├── Init_And_LoadData.xaml
│   ├── Validate_Row.xaml
│   ├── Odoo_Authenticate.xaml
│   ├── Odoo_SearchProduct.xaml
│   ├── Odoo_CreateOrUpdate.xaml
│   └── Generate_Outputs.xaml
│
├── Tests/
│   ├── Test_CreateOrUpdate.xaml
│   ├── Test_GenerateOutputs.xaml
│   ├── Test_SearchProduct.xaml
│   └── Test_ValidateRow.xaml
│
├── Main.xaml
└── project.json
```

### Workflow Responsibilities

| Workflow | Responsibility |
|---|---|
| `Init_And_LoadData.xaml` | Loads configuration and Excel data, validates the input schema, and initializes processing structures |
| `Validate_Row.xaml` | Validates product references, names, prices, and duplicate references |
| `Odoo_Authenticate.xaml` | Authenticates against Odoo through JSON-RPC and returns the UID |
| `Odoo_SearchProduct.xaml` | Searches `product.product` using `default_code` and retrieves matching product information |
| `Odoo_CreateOrUpdate.xaml` | Executes controlled product creation, updates, idempotency checks, and ambiguity protection |
| `Generate_Outputs.xaml` | Calculates processing KPIs and generates Excel reports and log summaries |
| `Main.xaml` | Coordinates the complete batch execution with row-level exception isolation |

---

## 🧪 Testing Strategy

Testing is organized around individual workflow verification and end-to-end synchronization scenarios.

### Test Dataset

The mandatory test dataset contains at least 15 product records.

| Scenario | Records | Expected Outcome |
|---|---:|---|
| New products | 6 | CREATE |
| Existing products with modifications | 4 | UPDATE |
| Existing unchanged products | 2 | UNCHANGED |
| Negative price | 1 | REJECT |
| Missing reference | 1 | REJECT |
| Duplicate reference | 1 | REJECT |

Additional API scenarios include:

- Ambiguous ERP references.
- Invalid authentication credentials.
- Invalid Odoo URLs.
- Unexpected JSON-RPC responses.
- API communication failures.
- Repeated execution and idempotency.

### Test Workflows

**Test_SearchProduct.xaml**

Validates the product search workflow, including:

- Reference not found (`MatchCount = 0`).
- Existing product found (`MatchCount = 1`).
- Product ID and retrieved product information.

**Test_CreateOrUpdate.xaml**

Covers the synchronization operations:

- CREATE.
- UNCHANGED.
- UPDATE.
- AMBIGUOUS reference rejection.
- Authentication failure.

### Documented Execution Evidence

The development history records successful Odoo authentication with UID `2` and a passing not-found search scenario.

An initial existing-product search test returned zero matches because the new `atlas_erp` database had not yet been seeded with `REF-EXIST-01`. This identified a test-data setup dependency rather than an authentication or JSON-RPC connectivity failure.

The complete test matrix is intended to verify all synchronization scenarios before release.

---

## 📊 Reporting & Traceability

Every execution generates two principal output artifacts.

### 1. Resultats_Traitement.xlsx

A structured Excel report containing two worksheets:

**Details**

Provides row-level processing information, including:

- Timestamp
- RowIndex
- Product reference
- Product name
- Product price
- Processing status
- Odoo Product ID
- Processing message

**Summary**

Provides aggregated processing indicators and execution KPIs.

### 2. execution_log.txt

A timestamped UTC audit trail recording processing events, row-level outcomes, and execution information.

This provides traceability for troubleshooting, operational review, and execution auditing.

---

## 🐳 Docker Infrastructure

The local development environment uses Docker Compose to run the ERP infrastructure.

| Service | Image | Purpose | Port |
|---|---|---|---|
| Odoo | `odoo:18.0` | ERP application and JSON-RPC API | `8069` |
| PostgreSQL | `postgres:15` | Odoo database backend | Internal |
| pgAdmin | pgAdmin image | Database administration | Configured in Compose |

**Development database:**

```text
atlas_erp
```

**Target ERP model:**

```text
product.product
```

The containerized environment provides a reproducible local setup for development and integration testing.

---

## 🔄 CI/CD & DevSecOps

The project uses GitHub Actions to introduce automated quality controls into the development workflow.

**Workflow file:**

```text
.github/workflows/ci-validate.yml
```

The CI pipeline is designed to execute validation on pushes and pull requests targeting the main branch.

### Automated Validation

| Check | Purpose |
|---|---|
| XAML XML validation | Detects malformed workflow files |
| Project JSON validation | Checks project metadata integrity |
| Secret scanning | Detects potentially hardcoded credentials |
| Dataset validation | Checks the mandatory Excel dataset schema and minimum row count |
| Odoo integration testing | Exercises JSON-RPC operations against ephemeral Odoo 18 and PostgreSQL 15 containers |

### Integration Scenarios

The Odoo integration job is designed to validate:

1. Authentication.
2. Product search with zero matches.
3. Product creation.
4. Product search with one match.
5. Product update.
6. Idempotent synchronization.

The distinction between static validation, API contract testing, and actual UiPath Robot execution is important: Linux-hosted GitHub Actions runners do not execute Windows UiPath workflows directly. Native `.xaml` execution requires a compatible Windows UiPath Robot environment.

---

## 👥 Collaborative Development

This project was developed through a paired engineering model using Git forks, feature branches, and pull requests.

### Partner A – Data Engineering & Validation

- Excel ingestion and schema validation.
- Product business rules.
- Duplicate detection.
- Reporting and audit logging.
- Batch orchestration integration.

### Partner B – ERP Integration & Infrastructure

- Odoo 18 Docker infrastructure.
- JSON-RPC authentication.
- Product search and synchronization.
- API error handling.
- Integration test workflows.
- GitHub Actions CI/CD.

### Git Collaboration Workflow

```text
Main Repository
      |
      ├── Partner A Fork
      |      └── Feature Branches
      |             └── Pull Requests
      |
      └── Partner B Fork
             └── Feature Branches
                    └── Pull Requests

              GitHub Actions CI
                     |
              Automated Validation
                     |
              Pull Request Review
                     |
               Main Branch
```

The workflows were separated to minimize simultaneous modifications to the same XAML files and reduce merge conflicts.

---

## 🔐 Security Considerations

Security is integrated into the development and deployment process.

- No production credentials are hardcoded into workflow expressions.
- `Config.template.json` provides a tracked configuration template.
- `Config.json` stores local runtime configuration and must remain Git-ignored.
- GitHub Actions scans workflow files for potentially hardcoded secrets.
- Odoo communication uses authenticated JSON-RPC requests.
- ERP modifications are performed through the official application API.
- Local test credentials are isolated from production credentials.

**Important:** Never commit `Data/Config.json`, passwords, database credentials, or other sensitive configuration values.

---

## 🚀 Getting Started

### Prerequisites

- UiPath Studio with Windows-compatible project support.
- UiPath.WebAPI.Activities.
- UiPath.Excel.Activities.
- Docker Desktop.
- Docker Compose.
- Git.
- Access to an Odoo 18 environment.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ERP_RPA_Product_Catalog_Import_and_Control.git

cd ERP_RPA_Product_Catalog_Import_and_Control
```

### 2. Start the Docker Environment

From the directory containing your Docker Compose configuration:

```bash
docker compose up -d
```

Verify that Odoo is accessible:

```text
http://localhost:8069
```

### 3. Configure Runtime Credentials

Copy the configuration template:

```text
Data/Config.template.json
```

Create a local:

```text
Data/Config.json
```

Populate the required configuration values:

```json
{
  "OdooUrl": "http://localhost:8069",
  "OdooDb": "atlas_erp",
  "OdooUser": "YOUR_USERNAME",
  "OdooPassword": "YOUR_PASSWORD"
}
```

Adapt the remaining paths if required by your local configuration.

### 4. Prepare the Excel Dataset

Place the source catalog at:

```text
Data/Input/catalogue_produits.xlsx
```

The workbook must contain a worksheet named:

```text
Catalogue
```

Required columns:

| Column | Description |
|---|---|
| Reference | Product internal reference (`default_code`) |
| Name | Product name |
| Price | Product selling price (`list_price`) |

Use at least 15 records to cover the mandatory scenarios.

### 5. Open the UiPath Project

Open:

```text
UiPath_Odoo_CatalogSync/project.json
```

Restore the required UiPath dependencies.

### 6. Execute the Automation

Run:

```text
Main.xaml
```

The robot will execute the ingestion, validation, authentication, product search, synchronization, and reporting stages.

### 7. Inspect the Results

Generated files:

```text
Data/Output/
├── Resultats_Traitement.xlsx
└── execution_log.txt
```

---

## 🎥 Project Demonstration

A video demonstration of the project is available here:

<p align="center">
  <a href="https://youtu.be/vHAhOX3ppfc">
    <img src="https://img.youtube.com/vi/vHAhOX3ppfc/maxresdefault.jpg" width="720" alt="UiPath Odoo CatalogSync demonstration"/>
  </a>
  <br/>
  <strong>▶ Watch the UiPath Odoo Catalog Synchronization Demo</strong>
</p>

---

## 👨‍💻 Authors & Contributors

| Avatar | Contributor |
|:--:|:--|
| <img src="https://github.com/TageYassir.png" width="120"/> | **Yassir Tagemouati** [@TageYassir](https://github.com/TageYassir) |
| <img src="https://github.com/AdilHABIB-9.png" width="40"/> | **Adil Habib** [@AdilHabib](https://github.com/AdilHABIB-9) |

---

## 🔮 Future Improvements

Potential extensions to the solution include:

- UiPath Orchestrator integration for centralized scheduling and monitoring.
- Secure credential management through Orchestrator Assets.
- Automated retry policies for transient API failures.
- More comprehensive API response validation.
- Expanded integration and regression testing.
- Support for larger product catalogs through optimized batch processing.
- Additional ERP synchronization modules.
- Advanced execution monitoring and operational dashboards.

---

## 📄 License

Add the appropriate open-source license before distributing or reusing this project.

---

<p align="center">
  <strong>UiPath_Odoo_CatalogSync</strong>
  <br/>
  Automating ERP Catalog Management Through Reliable RPA and API Integration.
  <br/><br/>
  Built with UiPath Studio • VB.NET • Odoo 18 • Docker • GitHub Actions
</p>
