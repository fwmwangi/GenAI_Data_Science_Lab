
# Generative AI in Data Science: Auditing, Iterating & Productionizing Commercial Analytics

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![SQL](https://img.shields.io/badge/SQL-SQLite%20%7C%20ANSI-orange?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-0.13%2B-4c72b0)](https://seaborn.pydata.org/)

> **Core Thesis:** Generative AI did not arrive to replace data scientists—it arrived to multiply their execution speed. In real-world Revenue Operations and Analytics, the highest-leverage work is no longer typing boilerplate from scratch; it is **critically arguing with the AI**, interrogating its business logic, catching silent statistical traps, and hardening first-pass outputs into auditable, decision-ready pipelines.

---

## Executive Summary

There is a persistent misconception that Generative AI will make data scientists obsolete. This repository demonstrates the opposite through **three end-to-end commercial scenarios** spanning Retail Working Capital, Marketing Attribution Telemetry, and Product Feature Rollout Segmentation.

Across every scenario, an AI-generated **V1 prototype** produced code that *ran cleanly*—yet contained subtle defects that would have quietly distorted executive decisions (unweighted financial averages, event-grain fan-out, silent VIP data loss, and non-SARGable SQL predicates). By applying a disciplined **5-step prompt engineering and audit workflow**, each prototype was challenged, refactored, tested against dirty-data edge cases, and upgraded into a production-minded analytical deliverable.

---

## The Human-in-the-Loop Workflow

Every notebook in this repository documents the full engineering trail rather than just the final script:

1. **Problem Definition & Agentic Framing:** Assigning an explicit commercial persona (e.g., *Principal Retail Ops Data Scientist*, *Staff Marketing Analytics Engineer*, *Head of Revenue Operations*) and locking in exact schemas and constraints.
2. **Baseline Generation (V1):** Treating the AI's initial output strictly as a rapid prototype—never as final truth.
3. **Adversarial Audit ("Arguing with the AI"):** Pressure-testing V1 for financial distortion, grain mismatches, silent row drops, date-math crashes, and query performance bottlenecks.
4. **Iterative Refinement:** Issuing targeted follow-up prompts to enforce defensive validation, logging, index optimization, and executive visualizations.
5. **Empirical Verification:** Running every final solution against synthetic dirty datasets (nulls, duplicates, negative values, clock skew, refunds, and boundary ties) to prove resilience.

---

## Repository Structure

```text
GenAI_Data_Science_Lab/
├── Scenario_1_Retail_Inventory.ipynb          # Working capital, turnover & stockout risk (Python/Pandas)
├── Scenario_2_Website_Analytics_Debug.ipynb   # Telemetry debugging, time handling & DQ audit (Python/Pandas)
├── Scenario_3_Customer_Segmentation_SQL.ipynb # CTE optimization, percentiles & EXPLAIN QUERY PLAN (SQL/SQLite)
├── .gitignore                                 # Excludes Jupyter checkpoint artifacts
└── README.md                                  # Project documentation & engineering takeaways

