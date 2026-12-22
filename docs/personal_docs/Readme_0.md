# Project 1: Uber Eats Marketplace Lakehouse

## 1. Project Initialization

Whenever we start a Data Engineering project, we should follow a proper project initialization process.

The objective is to create a structured repository, manage dependencies, organize documentation, and prepare the project for deployment.

### Step 1: Create a GitHub Repository

First, create a new repository on GitHub.

Example repository name:

```text
uber-eats-marketplace-lakehouse
```

Clone the repository into your local Windows machine.

```bash
git clone <your-github-repository-url>
```

Navigate into the project directory:

```bash
cd uber-eats-marketplace-lakehouse
```

**Why do we need GitHub?**

- Maintain project source code.
- Track code changes using Git.
- Collaborate with other developers.
- Maintain different branches.
- Integrate CI/CD workflows.
- Maintain project history.

---

## 2. Create a Python Virtual Environment

A Virtual Environment provides an isolated Python environment for a particular project.

It allows us to install and manage project dependencies separately without affecting other Python projects.

Create a virtual environment:

```bash
python -m venv .venv
```

### Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

**Windows CMD:**

```cmd
.venv\Scripts\activate.bat
```

After activation, you will see:

```text
(.venv) C:\Projects\uber-eats-marketplace-lakehouse>
```

The `(.venv)` indicates that the virtual environment is activated.

### Deactivate the Environment

```bash
deactivate
```

**Important:** Each project should have its own virtual environment so that package dependencies remain isolated.

---

## 3. Create project.toml

### TOML stands for Tom's Obvious Minimal Language.

We create a `project.toml` file to define our project information and dependencies.

It provides a human-readable configuration format.

**Important:** The standard Python packaging configuration filename is `pyproject.toml`, not `project.toml`.

The following configuration should therefore be saved as `pyproject.toml`.

### pyproject.toml

```toml
[project]
name = "uber-eats-marketplace-lakehouse"
version = "0.1.0"
description = "Production-minded Uber Eats marketplace lakehouse reference implementation for Databricks Free Edition."
requires-python = ">=3.10"

dependencies = [
  "pyyaml>=6.0.1",
]

[project.optional-dependencies]
dev = [
  "pyspark>=3.5.0,<3.6.0",
  "pytest>=8.0.0",
  "ruff>=0.5.0",
]

[tool.pytest.ini_options]
pythonpath = ["src"]
testpaths = ["tests"]

[tool.ruff]
line-length = 100
target-version = "py310"

[tool.ruff.lint]
select = ["E4", "E7", "E9", "F"]
```

### Understanding the Configuration

#### A. Project Information

```toml
[project]
name = "uber-eats-marketplace-lakehouse"
version = "0.1.0"
description = "Production-minded Uber Eats marketplace lakehouse reference implementation for Databricks Free Edition."
requires-python = ">=3.10"
```

| Property | Purpose |
|---|---|
| name | Project name |
| version | Project version |
| description | Project description |
| requires-python | Minimum supported Python version |

#### B. Dependencies

```toml
dependencies = [
  "pyyaml>=6.0.1",
]
```

These are the main dependencies required by the project.

#### C. Development Dependencies

```toml
[project.optional-dependencies]
dev = [
  "pyspark>=3.5.0,<3.6.0",
  "pytest>=8.0.0",
  "ruff>=0.5.0",
]
```

These packages are required for development and testing.

| Package | Purpose |
|---|---|
| PySpark | Distributed data processing |
| Pytest | Automated testing |
| Ruff | Code linting and formatting |

#### D. Pytest Configuration

```toml
[tool.pytest.ini_options]
pythonpath = ["src"]
testpaths = ["tests"]
```

- `pythonpath`: Adds the `src` directory to the Python import path during tests.
- `testpaths`: Specifies where Pytest should discover test files.

#### E. Ruff Configuration

```toml
[tool.ruff]
line-length = 100
target-version = "py310"

[tool.ruff.lint]
select = ["E4", "E7", "E9", "F"]
```

| Configuration | Purpose |
|---|---|
| line-length | Maximum preferred line length |
| target-version | Target Python version |
| E4 | Import-related pycodestyle errors |
| E7 | Statement-related pycodestyle errors |
| E9 | Runtime-related pycodestyle errors |
| F | Pyflakes checks |

---

## 4. Install Project Dependencies

Once `pyproject.toml` is created, install the project and its development dependencies.

```bash
python -m pip install -e ".[dev]"
```

### Understanding the Command

| Part | Meaning |
|---|---|
| python -m pip | Runs pip using the selected Python interpreter |
| install | Installs the package |
| -e | Editable installation |
| . | Current project directory |
| [dev] | Installs the optional dev dependency group |

### What happens when we execute it?

Python reads the `pyproject.toml` configuration and installs:

**Main Dependencies:**
- PyYAML

**Development Dependencies:**
- PySpark
- Pytest
- Ruff

The packages are installed into the currently activated virtual environment.

### What is Editable Installation?

Editable installation means the project is installed in a way that keeps its source code linked to the working directory.

If we modify our Python source files, we generally do not need to reinstall the project after every code change.

### Verify Installed Packages

```bash
pip list
```

Check individual packages:

```bash
pytest --version
ruff --version
pyspark --version
```

**Important:** Because we activated `.venv` before installation, these packages are installed in our project's virtual environment, not globally.

---

## 5. Data Generator Folder

We have added a `data_generator` folder to our project.

This folder contains Python scripts responsible for generating large amounts of sample or synthetic data.

### Why do we need a Data Generator?

In real-world Data Engineering projects, we often need large datasets to test our pipelines.

For our Uber Eats Marketplace project, we need data such as:

- Customers
- Restaurants
- Orders
- Delivery Partners
- Payments
- Order Items

Instead of manually creating thousands of records, we use Python scripts to generate random sample data.

### Example Structure

```text
data_generator/
│
├── generate_customers.py
├── generate_restaurants.py
├── generate_orders.py
├── generate_delivery_partners.py
└── generate_payments.py
```

When we execute a particular Python script, it generates the corresponding dataset.

Example:

```bash
python data_generator/generate_orders.py
```

**Benefits:**

- Generate large datasets.
- Test data ingestion pipelines.
- Simulate real-world business scenarios.
- Test incremental loading.
- Test duplicate and invalid records.
- Test pipeline performance.

---

## 6. Docs Folder

We have also created a `docs` folder to maintain project-related documentation.

This folder contains technical explanations, architecture information, implementation details, and learning notes.

### Example Structure

```text
docs/
│
├── project-overview.md
├── architecture.md
├── medallion-architecture.md
├── data-modeling.md
├── data-pipeline-design.md
├── ci-cd-workflow.md
└── databricks-setup.md
```

**Why do we need documentation?**

- Understand the project architecture.
- Maintain technical knowledge.
- Explain implementation decisions.
- Prepare for Data Engineering interviews.
- Help other developers understand the project.

---

# Databricks Asset Bundles (DAB)

## 7. What is databricks.yml?

`databricks.yml` is the main configuration file used by Databricks Asset Bundles (DAB).

It tells Databricks how to configure, validate, and deploy our Data Engineering project into different Databricks workspaces.

Think of it as the deployment blueprint of our Databricks project.

### Why do we need databricks.yml?

Our project contains:

- Python scripts.
- PySpark transformations.
- SQL queries.
- Databricks Jobs.
- Data pipelines.
- Workflow configurations.

Now we want to deploy these resources into different environments, such as Development and Production.

`databricks.yml` defines how this deployment should happen.

### Example

```text
uber-eats-marketplace-lakehouse/
│
├── databricks.yml
│
├── resources/
│   ├── jobs.yml
│   └── pipelines.yml
│
├── src/
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── data_generator/
├── docs/
├── tests/
│
└── pyproject.toml
```

---

## 8. Understanding Resources in databricks.yml

In our project, we have defined three major Databricks Jobs.

```yaml
resources:
  jobs:

    uber_eats_marketplace_bootstrap:
      # Initial setup job

    uber_eats_marketplace_lakehouse:
      # Main data processing pipeline

    uber_eats_marketplace_gold_maintenance:
      # Gold layer maintenance job
```

### A. uber_eats_marketplace_bootstrap

This job is responsible for the initial setup of our Lakehouse environment.

It is generally executed manually when setting up a new environment.

Responsibilities include:

- Creating Unity Catalog objects.
- Creating schemas.
- Creating volumes.
- Creating Audit tables.
- Creating Data Quality tables.
- Preparing the initial project infrastructure.

Once the environment is initialized, we do not need to run this setup job for every normal data pipeline execution.

### B. uber_eats_marketplace_lakehouse

This is the main Data Engineering pipeline.

It handles the complete data processing flow.

Execution sequence:

```text
          SOURCE DATA
               |
               v
         BRONZE LAYER
               |
               v
         SILVER LAYER
               |
               v
       DATA QUALITY CHECK
               |
               v
          GOLD LAYER
               |
               v
       BUSINESS ANALYTICS
```

Responsibilities:

- Ingest source data.
- Process raw records.
- Clean and transform data.
- Perform Data Quality checks.
- Generate business-ready analytical tables.

### C. uber_eats_marketplace_gold_maintenance

This job is responsible for maintaining and optimizing Gold Layer tables.

It executes specific maintenance-related notebooks.

Typical responsibilities may include:

- Delta table optimization.
- File compaction.
- Vacuum operations where appropriate.
- Maintaining analytical table performance.

**Important:** Maintenance operations must be configured with suitable retention and safety policies, particularly in production.

### Difference Between the Three Jobs

| Job | Purpose | Execution |
|---|---|---|
| Bootstrap | Initial environment setup | Manual / Initial setup |
| Lakehouse | Main data processing | Regular pipeline execution |
| Gold Maintenance | Gold table optimization | Scheduled / Manual |

---

## 9. Configuration Related Things

We maintain configuration values using key-value pairs.

These values control how our project behaves during execution and deployment.

Example:

```yaml
variables:
  catalog:
    description: Unity Catalog name
    default: ue_marketplace_lakehouse_dev
```

Here:

- `catalog` is the configuration key.
- `ue_marketplace_lakehouse_dev` is its default value.

We can reference the variable elsewhere in our bundle configuration.

Example:

```yaml
${var.catalog}
```

This helps us avoid hardcoding environment-specific values in multiple places.

### Why do we need configuration management?

Suppose we have two environments:

| Environment | Catalog |
|---|---|
| Development | ue_marketplace_lakehouse_dev |
| Production | ue_marketplace_lakehouse_prod |

Instead of changing the Python code for every environment, we pass the appropriate configuration value during deployment.

---

# Databricks CLI

## 10. What is Databricks CLI?

Databricks CLI stands for **Databricks Command Line Interface**.

It allows developers to interact with Databricks workspaces directly through a terminal.

We use it for:

- Authenticating with Databricks.
- Managing workspace resources.
- Validating Asset Bundles.
- Deploying Databricks Jobs.
- Running deployed jobs.
- Automating deployment through CI/CD.

---

## 11. Install Databricks CLI

For Windows, we use WinGet to install the official Databricks CLI.

```powershell
winget install Databricks.DatabricksCLI
```

### Important

We install Databricks CLI globally, not inside our project virtual environment.

Why?

Because Databricks CLI is a standalone command-line executable, not a normal Python project dependency.

We can use the same CLI installation across multiple Data Engineering projects.

### Verify Installation

```powershell
databricks -v
```

This displays the installed CLI version.

---

## 12. Connect Databricks CLI to a Workspace

After installation, we need to authenticate our local Databricks CLI with our Databricks workspace.

### Command

```powershell
databricks auth login --host https://your-workspace-url
```

Example workspace URL:

```text
https://dbc-d803b80d-8e2d.cloud.databricks.com/
```

Execute:

```powershell
databricks auth login --host https://dbc-d803b80d-8e2d.cloud.databricks.com/
```

### What happens next?

The CLI asks for a Databricks profile name.

Example:

```text
✔ Databricks profile name [dbc-d803b80d-8e2d]:
```

We can provide our own profile name:

```text
databricks_dev_profile
```

Expected output:

```text
Profile databricks_dev_profile was successfully saved
```

### What is a Databricks Profile?

A profile stores the authentication configuration required to connect to a particular Databricks workspace.

It typically includes:

- Workspace host URL.
- Authentication configuration.
- Profile name.

With the supported authentication flow, the CLI handles the authentication process and stores the local credentials securely.

This means we do not need to manually enter an access token every time we execute a command.

**Important:** Do not store access tokens or credentials directly in your project source code or GitHub repository.

The local Databricks CLI configuration is generally stored in:

```text
C:\Users\<username>\.databrickscfg
```

---

## 13. Check Databricks Authentication Profiles

To check the configured profiles:

```powershell
databricks auth profiles
```

Example output:

```text
Name                              Host
databricks_dev_profile (Default)  https://dbc-d803b80d-8e2d.cloud.databricks.com
```

The `Valid` column indicates whether the CLI can successfully validate the configured authentication profile.

### What does Default mean?

If a profile is marked as Default, the Databricks CLI can use it automatically when no other profile is specified.

If we have multiple profiles, we can explicitly choose one using:

```powershell
--profile databricks_dev_profile
```

For example:

```powershell
databricks bundle validate -t dev --profile databricks_dev_profile
```

If the profile is already the default, we do not need to specify `--profile`.

---

# Bundle Validation and Deployment

## 14. What is Bundle Validation?

Before deploying our project to Databricks, we should validate the bundle configuration.

Validation checks whether our bundle configuration and resource definitions are valid.

### Command

```powershell
databricks bundle validate -t dev
```

If our profile is not the default:

```powershell
databricks bundle validate -t dev --profile databricks_dev_profile
```

### Example Output

```text
Name: uber-eats-marketplace-lakehouse

Target: dev

Workspace:
  User: <authenticated-user>
  Path: /Workspace/Users/<authenticated-user>/.bundle/uber-eats-marketplace-lakehouse/dev

Validation OK!
```

### What happens during validation?

- Reads `databricks.yml`.
- Loads referenced resource configurations.
- Checks the selected deployment target.
- Resolves bundle variables.
- Validates resource definitions.
- Prepares the deployment configuration.

If something is incorrect, the CLI reports validation errors or warnings.

### Important: Validation Does Not Mean Deployment

When we execute:

```powershell
databricks bundle validate -t dev
```

It only validates our bundle configuration.

It does not deploy our jobs or upload the project files as a deployment operation.

The `.databricks` folder may contain local CLI or bundle-related state and configuration, depending on the CLI operation. The actual remote deployment state is maintained in the configured Databricks workspace bundle deployment directory.

---

## 15. Deploy a Databricks Asset Bundle

After successful validation, we can deploy our bundle to the Development workspace.

### Command

```powershell
databricks bundle deploy -t dev
```

If our profile is not the default:

```powershell
databricks bundle deploy -t dev --profile databricks_dev_profile
```

### What happens during deployment?

1. Databricks CLI reads the bundle configuration.
2. It prepares the project files.
3. It uploads the required files to the Databricks workspace.
4. It creates or updates the configured resources.
5. It maintains deployment state.

### Example Deployment Output

```text
Uploading bundle files to
/Workspace/Users/<authenticated-user>/.bundle/uber-eats-marketplace-lakehouse/dev/files...

Created jobs.uber_eats_marketplace_bootstrap

Created jobs.uber_eats_marketplace_lakehouse

Created jobs.uber_eats_marketplace_gold_maintenance

Files: 581 uploaded, 0 deleted

Resources: 3 created, 0 changed, 0 deleted, 0 unchanged
```

### Understanding the Output

| Output | Meaning |
|---|---|
| Files: 581 uploaded | Project files uploaded to workspace |
| 0 deleted | No existing files deleted |
| 3 created | Three Databricks resources created |
| 0 changed | No existing resources updated |
| 0 unchanged | No resources were already unchanged |

The three Jobs are now deployed into our Databricks workspace.

---

## 16. Where Can We See Deployed Jobs?

After successful deployment:

1. Open your Databricks workspace.
2. Navigate to Jobs & Pipelines.
3. Find the deployed project jobs.

You should be able to see:

```text
Jobs & Pipelines
│
├── uber_eats_marketplace_bootstrap
│
├── uber_eats_marketplace_lakehouse
│
└── uber_eats_marketplace_gold_maintenance
```

From there, you can inspect the job configuration, tasks, and execution history.

**Important:** Deploying a bundle creates or updates the resources. It does not automatically execute all the jobs.

To execute a deployed job, use:

```powershell
databricks bundle run uber_eats_marketplace_bootstrap -t dev
```

For the main pipeline:

```powershell
databricks bundle run uber_eats_marketplace_lakehouse -t dev
```

For Gold maintenance:

```powershell
databricks bundle run uber_eats_marketplace_gold_maintenance -t dev
```

---

# Complete Project Setup Workflow

## 17. All Commands in Execution Order

Here is the complete sequence of commands used during our project initialization and deployment.

### Step 1: Clone Repository

```bash
git clone <your-github-repository-url>
cd uber-eats-marketplace-lakehouse
```

### Step 2: Create Virtual Environment

```bash
python -m venv .venv
```

### Step 3: Activate Environment

```powershell
.venv\Scripts\Activate.ps1
```

### Step 4: Install Project Dependencies

```bash
python -m pip install -e ".[dev]"
```

### Step 5: Install Databricks CLI

```powershell
winget install Databricks.DatabricksCLI
```

### Step 6: Authenticate with Databricks

```powershell
databricks auth login --host https://your-workspace-url
```

### Step 7: Check Authentication

```powershell
databricks auth profiles
```

### Step 8: Validate Bundle

```powershell
databricks bundle validate -t dev
```

### Step 9: Deploy Bundle

```powershell
databricks bundle deploy -t dev
```

### Step 10: Run Bootstrap Job

```powershell
databricks bundle run uber_eats_marketplace_bootstrap -t dev
```

### Step 11: Run Main Lakehouse Pipeline

```powershell
databricks bundle run uber_eats_marketplace_lakehouse -t dev
```

---

# 18. Concepts Learned

| No. | Concept | Purpose |
|---|---|---|
| 1 | GitHub Repository | Source code management |
| 2 | Git Clone | Download repository locally |
| 3 | Virtual Environment | Isolated Python environment |
| 4 | pyproject.toml | Project metadata and dependencies |
| 5 | Editable Installation | Install project in editable mode |
| 6 | PySpark | Distributed data processing |
| 7 | Pytest | Automated testing |
| 8 | Ruff | Code quality and formatting |
| 9 | Data Generator | Synthetic data generation |
| 10 | Project Documentation | Maintain technical information |
| 11 | Databricks Asset Bundles | Databricks resource deployment |
| 12 | databricks.yml | Main bundle configuration |
| 13 | Databricks Jobs | Pipeline execution management |
| 14 | Configuration Variables | Environment-specific configuration |
| 15 | Databricks CLI | Workspace interaction |
| 16 | Authentication Profiles | Manage workspace authentication |
| 17 | Bundle Validation | Validate deployment configuration |
| 18 | Bundle Deployment | Upload files and deploy resources |

---

# 19. Current Project Milestone

Our Uber Eats Marketplace Lakehouse project has reached the Databricks deployment stage.

### Completed Activities

- Created GitHub repository and cloned it locally.
- Created and activated Python virtual environment.
- Configured project dependencies.
- Added Data Generator scripts.
- Created project documentation.
- Configured Databricks Asset Bundles.
- Defined Bootstrap, Lakehouse, and Gold Maintenance jobs.
- Installed Databricks CLI.
- Authenticated with the Databricks workspace.
- Validated the Development bundle.
- Successfully deployed all three Databricks Jobs.

### Next Implementation Stage

**Unity Catalog Infrastructure Setup**

We will execute the Bootstrap job to prepare:

- Catalog.
- Bronze, Silver, Gold, DQ, Audit, and Config schemas.
- Bronze Volumes.
- Pipeline Watermark table.
- Pipeline Runs table.
- Data Quality tables.

After that, we will continue with source data ingestion and the Bronze Layer implementation.

---

**Project 1: Uber Eats Marketplace Lakehouse**

*Building an industry-oriented Data Engineering platform using Python, PySpark, Databricks, Delta Lake, Unity Catalog, and AWS.*

