# Incident Auto-Diagnosis

An automated incident triage workflow for SRE teams.

## Objective
This project aims to automate the first stage of incident investigation by:
- receiving alerts
- collecting logs and metrics
- running diagnostic checks
- generating a triage report
- notifying engineers

## Initial Project Structure
- `dags/` - Airflow DAG definitions
- `collectors/` - scripts for fetching logs and metrics
- `diagnostics/` - system diagnostic scripts
- `reports/` - incident report generation
- `configs/` - rules and configuration
- `docs/` - project documentation