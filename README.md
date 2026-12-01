# Coop Credit Engine

![CI workflow status](https://github.com/ricardoribs/Coop-Credit-Engine/actions/workflows/ci.yml/badge.svg)

A portfolio demonstration of a batch credit-risk pipeline using Apache Airflow, PySpark, and PostgreSQL. The workflow generates synthetic borrower and credit-bureau records, applies transparent rule-based checks, and stores the results for analysis.

## Executive Summary

The project demonstrates a modular data engineering workflow for credit-risk analysis. Airflow coordinates data generation, Spark transformations, and a PostgreSQL load. The credit rules are isolated in `src/transformations.py` and covered by unit tests.

This repository uses randomly generated sample data. It does not connect to a real cooperative, credit bureau, Databricks workspace, or other external system. It is a technical demonstration, not a lending product or a validated credit model.

## Architecture

```mermaid
flowchart LR
    A[Airflow DAG] --> B[Generate 199 synthetic borrower records]
    B --> C[Borrower profile CSV]
    B --> D[Synthetic credit bureau CSV]
    C --> E[PySpark join and rule evaluation]
    D --> E
    E --> F[Analysis results CSV]
    F --> G[(PostgreSQL table: analise_credito)]
    A -. orchestrates .-> B
    A -. orchestrates .-> E
    A -. orchestrates .-> G
```

The current Docker Compose setup runs Airflow with `LocalExecutor` and does not define a separate Spark cluster. The Spark session runs as part of the Airflow task environment.

## Credit Decision Rules

The DAG is named `coop_credit_pipeline_v2` and runs three tasks in sequence:

1. `gerar_dados` creates 199 synthetic borrower records and 199 synthetic bureau records, then writes them to `/tmp/clientes_interno.csv` and `/tmp/bureau_externo.csv`.
2. `motor_spark_modular` joins the files by `cliente_id`, calculates a suggested installment capacity, and assigns a decision status.
3. `carga_dw` writes the result to the PostgreSQL table `analise_credito`.

The transformation in `src/transformations.py` applies these rules:

- `limite_parcela_segura` is calculated as 30% of `renda_mensal`.
- A record is marked `REPROVADO_RISCO` if `restricao_spc` is `S` or `divida_total_mercado` is greater than 10 times `renda_mensal`.
- All other records are marked `APROVADO`.

The installment capacity is an output metric; the current code does not compare it with a requested installment when assigning the decision status. Each DAG run replaces the `analise_credito` table and generates new random input data.

## Technology Stack

- Apache Airflow 2.9.1 for orchestration
- Apache Spark through PySpark for DataFrame transformations
- PostgreSQL 13 for Airflow metadata and pipeline output
- Python, pandas, and pytest
- Docker Compose for the local environment
- GitHub Actions for continuous integration

## Repository Structure

```text
Coop-Credit-Engine/
|-- .github/workflows/ci.yml   # Automated test workflow
|-- dags/credit_risk_etl.py    # Airflow DAG and pipeline tasks
|-- docs/adr/                  # Architecture decision record
|-- src/transformations.py     # Modular credit decision rules
|-- tests/                     # PySpark unit tests
|-- Dockerfile                 # Airflow image with Java and data dependencies
|-- docker-compose.yaml        # Airflow and PostgreSQL services
|-- requirements.txt           # Python dependencies
|-- Makefile                   # Common setup, test, format, and cleanup commands
|-- airflow.PNG                # Airflow graph screenshot
|-- resultado.PNG              # Sample database result screenshot
`-- README.md
```

## Run with Docker Compose

### Requirements

- Git
- Docker Engine with the Docker Compose plugin, or Docker Desktop with Compose enabled
- Local ports `8080` and `5432` available

Clone the repository and start the services:

```bash
git clone https://github.com/ricardoribs/Coop-Credit-Engine.git
cd Coop-Credit-Engine
docker compose up --build -d
```

Open [http://localhost:8080](http://localhost:8080) and sign in with the local demonstration account:

- Username: `airflow`
- Password: `airflow`

### Configure the PostgreSQL Connection

The DAG expects an Airflow connection with ID `airflow_db`. The Compose file does not create this connection automatically.

In Airflow, open **Admin > Connections** and add a connection with these values:

| Field | Value |
| --- | --- |
| Connection Id | `airflow_db` |
| Connection Type | `Postgres` |
| Host | `postgres` |
| Database | `airflow` |
| Username | `airflow` |
| Password | `airflow` |
| Port | `5432` |

### Trigger the Pipeline

The DAG has no schedule and is paused by default. Find `coop_credit_pipeline_v2` in the Airflow UI, unpause it, and select **Trigger DAG**.

After a successful run, inspect the result counts from the PostgreSQL container:

```bash
docker compose exec postgres psql -U airflow -d airflow -c "SELECT status_analise, COUNT(*) FROM analise_credito GROUP BY status_analise;"
```

To stop the services and keep the database volume:

```bash
docker compose down
```

To also remove the database volume and its stored data:

```bash
docker compose down -v
```

## Run the Unit Tests Locally

Local test execution requires Python dependencies from `requirements.txt` and Java 17 for PySpark. The GitHub Actions workflow uses Python 3.10 and Java 17.

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

On Linux or macOS, set the project root on `PYTHONPATH` when running pytest:

```bash
PYTHONPATH=. pytest tests/ -v
```

In PowerShell:

```powershell
$env:PYTHONPATH = (Get-Location).Path
pytest tests/ -v
```

The CI workflow runs these tests on pushes and pull requests targeting `main`.

## Demonstration Evidence

### Airflow DAG

![Airflow DAG execution graph](airflow.PNG)

### Sample database output

![Sample credit analysis output](resultado.PNG)

## Scope and Limitations

- The input data is synthetic and regenerated randomly on each run.
- The bureau data is simulated; no external bureau or customer system is integrated.
- The decision is based on two fixed rules. The project does not train or validate a statistical or machine-learning credit model.
- The output is not suitable for real lending decisions. A production system would require data governance, security controls, model and policy validation, monitoring, auditability, and appropriate fairness and regulatory reviews.
- The Compose configuration uses demonstration credentials and exposes PostgreSQL on port `5432`. Do not use these defaults with real or sensitive data.