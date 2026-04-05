# Autoflow Analytics

## Overview

Autoflow Analytics is a Databricks-based data platform that models the ingestion and transformation of automobile operational data.

The project demonstrates how to design and implement an end-to-end data pipeline using:

* PySpark DataFrame transformations
* Structured Streaming
* Auto Loader for incremental ingestion
* Delta Lake for reliable storage and processing

The focus is on building a clear and scalable ELT (Extract, Load, Transform) pipeline that reflects real-world data engineering patterns.

---

## Architecture

The platform follows a layered data architecture:

### Raw Layer (`autoflow.raw`)

* Ingests JSON data from Unity Catalog volumes using Auto Loader
* Applies explicit schemas during ingestion
* Adds ingestion metadata (timestamps, source file paths)
* Stores data in Delta tables

### Silver Layer (`autoflow.silver`)

* Cleans and standardizes raw data
* Handles nulls, data types, and deduplication
* Applies business logic transformations
* Implements change data capture (CDC) using merge logic

### Analytics Layer (`autoflow.analytics`)

* Produces business-ready datasets
* Aggregates operational data into metrics
* Supports analytical and reporting use cases

---

## Data Model

The project uses three primary datasets:

### Vehicle Events

High-volume operational data representing telemetry and diagnostic events:

* Event type, timestamps, mileage, fuel levels
* Diagnostic codes and location tracking

### Repair Orders

Change-driven dataset representing maintenance workflows:

* Repair status, cost, technician, timestamps
* Designed to simulate incremental updates for CDC processing

### Service Locations

Reference dataset used for enrichment:

* Location, region, and operational attributes

---

## Key Features

### Incremental Ingestion

Auto Loader is used to process new files as they arrive, enabling efficient and scalable ingestion without reprocessing existing data.

### Structured Streaming

Streaming is used to simulate incremental pipelines while maintaining deterministic execution.

### Schema Enforcement

Explicit PySpark schemas are applied during ingestion to ensure consistent data structure and avoid schema drift.

### Delta Lake Integration

Delta tables provide:

* ACID transactions
* Schema enforcement
* Efficient incremental writes

### CDC and Merge Handling

Repair order data is processed using explicit merge logic to handle inserts and updates, providing a clear understanding of change data capture without relying on higher-level abstractions.

### PySpark Transformations

Core transformations are implemented using PySpark DataFrame APIs, including:

* Column transformations
* Joins
* Aggregations
* Window functions

---

## Project Structure

```
autoflow-analytics/
│
├── common/                # Shared configuration (paths, constants)
├── governance/            # Catalog, schema, and volume setup
├── ingestion/             # Data generation and raw ingestion logic
├── schemas/               # PySpark schema definitions
├── transformations/       # Silver layer transformations
├── cdc/                   # Merge logic for incremental updates
├── analytics/             # Business-ready datasets and metrics
└── notebooks/             # Orchestrated execution workflows
```

---

## Technologies

* Databricks (Unity Catalog, Volumes)
* Apache Spark (PySpark)
* Delta Lake
* Auto Loader

---

## Execution Flow

1. Generate synthetic JSON data and write to Unity Catalog volumes
2. Ingest data into Delta tables using Auto Loader and Structured Streaming
3. Validate and standardize data in the Silver layer
4. Apply merge logic for incremental updates
5. Produce analytical datasets for downstream consumption

---

## Purpose

This project demonstrates how to build a robust and scalable data pipeline using core Databricks and Spark capabilities. It emphasizes clear data flow, incremental processing, and strong separation between ingestion, transformation, and analytical layers.

---
