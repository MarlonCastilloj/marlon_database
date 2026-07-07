# EcoMarket Riwi S.A.S. - Data Governance & Business Intelligence System

A production-ready, centralized database infrastructure designed to transform fragmented spreadsheet workflows into a single source of truth for high-stakes executive decision-making.

---

## 🎯 Project Vision
This repository drives the digital transformation of **EcoMarket Riwi S.A.S.** By applying rigorous Third Normal Form (3NF) standards, this solution eradicates critical operational inefficiencies—such as duplicate customer profiles, geographical naming conflicts, and broken order tracking—establishing an optimized foundation for scalable operations.

## 🛠️ Technology Stack
* **Core Data Engine:** MySQL Server (Optimized for CLI, local deployments, and MySQL Workbench)
* **Structured Language:** Advanced SQL (DDL for schema architecture; DML for record manipulation)
* **Documentation Standards:** Technical Markdown

---

## 📐 Data Quality & Normalization Philosophy
The database ecosystem evolved through a systematic data-cleansing pipeline:

1. **Diagnostic Phase (UNF):** Isolated and flagged critical redundancies regarding customer profiles, duplicate products, and scattered distribution logs across unvalidated sheets.
2. **Data Atomicity (1FN):** Deconstructed data fields into their lowest indivisible units and assigned unique identifiers (`id`) to all system layers.
3. **Master Catalog Isolation (2FN):** Eliminated partial dependencies by separating master business entities into independent lookup tables (`cities`, `customers`, `distribution_centers`, `categories`).
4. **Transactional Decoupling (3FN):** Suppressed transitive dependencies, isolating core business transactions (`orders`, `order_details`) from master records to guarantee absolute referential integrity.

---

## 🗂️ Information Architecture
The relational schema consists of 7 tightly coupled, normalized tables:

