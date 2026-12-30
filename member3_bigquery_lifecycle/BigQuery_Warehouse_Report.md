# DAY 09 – GCP DATA ENGINEERING HACKATHON
# INDIVIDUAL PROJECT REPORT

## Project Title: Real-Time Mobility Intelligence & BigQuery Analytics Platform

**Team Member:** Twinkle Meska
**Team Role:** Member 3 – BigQuery Warehouse & Trip Lifecycle  
**Technology Stack:** Google Cloud BigQuery, SQL, Google Cloud Storage, Python, Data Warehousing

---

## 1. Abstract

The Real-Time Mobility Intelligence and BigQuery Analytics Platform is designed to process mobility-related information and convert it into meaningful operational insights. The platform works with different types of data, including trips, GPS events, stream events, payments, vehicles, drivers, and service incidents.

My assigned responsibility is the BigQuery Warehouse and Trip Lifecycle module. This module focuses on designing a structured data warehouse, loading source data into BigQuery, transforming raw records into refined datasets, and reconstructing the complete lifecycle of mobility trips.

The main objective is to organise mobility data into different warehouse layers and make it suitable for analytical queries. The module also focuses on calculating trip duration, pickup waiting time, vehicle utilisation, and identifying invalid or incomplete trip-event sequences.

---

## 2. Problem Statement

Mobility platforms generate large amounts of data from different sources. Trip information, GPS updates, payment transactions, and event records may be stored separately and may contain duplicate records, missing values, inconsistent timestamps, or incomplete event sequences.

Without a structured data warehouse, it becomes difficult to combine this information and understand the complete journey of a trip.

For example, a trip may contain several events such as BOOKED, DRIVER_ASSIGNED, ARRIVED, STARTED, and COMPLETED. These events must be organised in the correct chronological order to reconstruct the actual trip lifecycle.

Therefore, a centralised warehouse is required to store, clean, transform, and analyse mobility data efficiently.

---

## 3. Project Objectives

The main objectives of my module are:

1. Design a structured BigQuery data warehouse.
2. Create separate raw, refined, and mart datasets.
3. Load the common mobility dataset into BigQuery.
4. Perform SQL-based data cleaning and transformations.
5. Identify duplicate, missing, and invalid records.
6. Implement incremental updates using BigQuery MERGE.
7. Understand partitioning and clustering for query optimisation.
8. Reconstruct trip lifecycle stages using event records.
9. Calculate trip duration and pickup waiting time.
10. Analyse vehicle utilisation using available operational information.
11. Identify incomplete and invalid trip-event sequences.
12. Prepare structured analytical tables for the reporting module.

---

## 4. Dataset Description

The project uses the common dataset:

**Day09_CityPulse_Synthetic_Dataset.zip**

The dataset contains the following mobility-related records:

| Dataset | Number of Records |
|---|---:|
| Trips | 100 |
| GPS Events | 302 |
| Stream Events | 423 |
| Payments | 61 |
| Vehicles | 20 |
| Drivers | 20 |
| Service Incidents | 5 |

The trip dataset provides trip-level information, while the stream events dataset contains event information required for lifecycle reconstruction.

The dataset also includes intentional data-quality scenarios such as duplicates, invalid records, orphan records, and late-arriving events. These scenarios are useful for testing the reliability of the warehouse and transformation logic.

---

## 5. Overall Project Architecture

My module is part of the central data warehousing layer of the complete mobility intelligence platform.

```text
             CITYPULSE DATASET
                     |
                     v
             GOOGLE CLOUD STORAGE
                     |
                     v
             DATA INGESTION LAYER
                     |
                     v
          EVENT PROCESSING – PUB/SUB
                     |
                     v
              GOOGLE BIGQUERY
                     |
          +----------+----------+
          |          |          |
          v          v          v
         RAW      REFINED      MART
       DATASET    DATASET     DATASET
          |          |          |
          v          v          v
      Source      Cleaned    Analytical
       Data        Data        Data
                     |
                     v
             TRIP LIFECYCLE
                ANALYSIS
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Trip       Trip       Vehicle
       Status    Duration   Utilisation
                     |
                     v
             ANALYTICAL OUTPUTS
                     |
                     v
           PAYMENT & KPI ANALYTICS
```

### Architecture Explanation

- **Google Cloud Storage:** Stores the organised source files.
- **Data Ingestion:** Loads source data into the processing environment.
- **Pub/Sub and Event Processing:** Handles streaming-style mobility events.
- **BigQuery:** Stores and transforms the mobility data.
- **Raw Layer:** Preserves the original source records.
- **Refined Layer:** Contains cleaned and standardised records.
- **Mart Layer:** Contains business-oriented analytical tables.
- **Trip Lifecycle Analysis:** Reconstructs the sequence of trip events.
- **Analytics:** Provides structured outputs for operational reporting.

---

## 6. BigQuery Data Warehouse Design

The warehouse follows a three-layer architecture consisting of Raw, Refined, and Mart datasets.

### 6.1 Proposed BigQuery Dataset Structure

```text
Google Cloud Project
│
└── citypulse_project
    │
    ├── citypulse_raw
    │   │
    │   ├── trips_raw
    │   ├── gps_events_raw
    │   ├── stream_events_raw
    │   ├── payments_raw
    │   ├── vehicles_raw
    │   ├── drivers_raw
    │   └── incidents_raw
    │
    ├── citypulse_refined
    │   │
    │   ├── trips_clean
    │   ├── gps_events_clean
    │   ├── stream_events_clean
    │   ├── payments_clean
    │   ├── vehicles_clean
    │   └── drivers_clean
    │
    └── citypulse_mart
        │
        ├── trip_lifecycle
        ├── trip_metrics
        ├── vehicle_utilisation
        └── operational_summary
```

These are proposed resource names. The final report should use the actual dataset and table names created in the GCP project.

### 6.2 Raw Layer

The raw layer stores the original source records with minimal transformation.

Its main purpose is to preserve the source information and provide a reliable starting point for further processing.

The raw layer contains tables for trips, GPS events, stream events, payments, vehicles, drivers, and incidents.

### 6.3 Refined Layer

The refined layer contains cleaned, validated, and standardised records.

The following operations can be performed:

- Identify duplicate records.
- Handle missing values.
- Validate trip and event identifiers.
- Standardise timestamp formats.
- Correct data types where appropriate.
- Identify invalid records.
- Prepare consistent data for analytical processing.

### 6.4 Mart Layer

The mart layer contains business-oriented tables that support analytical queries.

Examples include:

- Trip lifecycle table.
- Trip metrics table.
- Vehicle utilisation table.
- Operational summary table.

These tables make it easier to analyse trip performance without repeatedly transforming raw data.

---

## 7. Warehouse Data Processing Architecture

The data processing workflow is:

```text
       SOURCE CSV / JSON FILES
                  |
                  v
          BIGQUERY DATA LOAD
                  |
                  v
              RAW TABLES
                  |
                  v
          SQL VALIDATION
                  |
                  v
       CLEANING AND STANDARDISATION
                  |
                  v
            REFINED TABLES
                  |
                  v
          SQL TRANSFORMATIONS
                  |
                  v
              MART TABLES
                  |
                  v
        TRIP LIFECYCLE ANALYSIS
                  |
                  v
          ANALYTICAL OUTPUTS
```

The workflow separates source data from processed data and final analytical results.

This makes the warehouse easier to maintain, validate, and extend when new mobility records arrive.

---

## 8. Technical Implementation

### 8.1 Loading Data into BigQuery

The source datasets are prepared for loading into BigQuery.

Each dataset is loaded into its corresponding raw table. The loading process must preserve important identifiers, timestamps, and relationships between records.

The schema of each table should be checked to ensure that the columns have appropriate data types.

### 8.2 SQL Data Cleaning

SQL is used to clean and standardise source records before they are used for analytical processing.

The cleaning process includes:

- Checking for NULL values.
- Identifying duplicate records.
- Validating identifiers.
- Checking timestamp formats.
- Handling invalid records.
- Standardising data types.

For example, duplicate detection can be performed using a suitable business key:

```sql
SELECT
    trip_id,
    COUNT(*) AS record_count
FROM
    `citypulse_project.citypulse_raw.trips_raw`
GROUP BY
    trip_id
HAVING
    COUNT(*) > 1;
```

This query identifies trip identifiers that appear more than once. The actual identifier and table names must match the source schema.

### 8.3 Incremental Data Processing Using MERGE

BigQuery MERGE is used to insert new records and update existing records based on a matching condition.

Instead of reloading the entire dataset whenever new information arrives, the warehouse can process only new or changed records.

Proposed workflow:

```text
       NEW INCOMING DATA
               |
               v
          STAGING TABLE
               |
               v
       MATCH USING BUSINESS KEY
               |
               v
          BIGQUERY MERGE
               |
          +----+----+
          |         |
          v         v
        UPDATE    INSERT
          |         |
          +----+----+
               |
               v
          REFINED TABLE
```

The MERGE operation supports incremental data processing and helps maintain updated warehouse tables.

### 8.4 Partitioning

Partitioning divides a large table into smaller sections based on a selected column.

For example, a trip table can be partitioned using a suitable trip-date or timestamp column.

When a query filters by the partition column, BigQuery can scan only the relevant partitions instead of scanning the entire table.

This helps reduce unnecessary data processing.

### 8.5 Clustering

Clustering organises table data based on selected columns.

For example, a table may be clustered using a frequently filtered or joined field such as a trip identifier.

Partitioning and clustering should be selected according to the actual table size and query workload.

---

## 9. Trip Lifecycle Reconstruction

One of the main responsibilities of my module is reconstructing the complete lifecycle of a mobility trip.

A trip passes through different stages, and these stages must be identified using the event records.

### 9.1 Expected Trip Lifecycle

```text
               BOOKED
                  |
                  v
           DRIVER_ASSIGNED
                  |
                  v
               ARRIVED
                  |
                  v
               STARTED
                  |
                  v
              COMPLETED
```

A trip may also move into a CANCELLED state.

### 9.2 Lifecycle Processing Architecture

```text
             STREAM EVENTS
                   |
                   v
          GROUP EVENTS BY TRIP ID
                   |
                   v
       ORDER BY EVENT TIMESTAMP
                   |
                   v
          IDENTIFY EVENT TYPES
                   |
                   v
         VALIDATE EVENT SEQUENCE
                   |
             +-----+-----+
             |           |
             v           v
           VALID       INVALID
             |           |
             v           v
      TRIP LIFECYCLE   FLAG FOR
          OUTPUT      INVESTIGATION
             |
             v
        TRIP METRICS
```

### 9.3 Lifecycle Processing Explanation

First, the event records are grouped using the appropriate trip identifier.

Next, the events are ordered using their timestamps to establish their chronological sequence.

The event types are then analysed to identify the different stages of each trip.

For example:

- BOOKED indicates that a trip has been created.
- DRIVER_ASSIGNED indicates that a driver has been assigned.
- ARRIVED indicates that the driver has reached the pickup location.
- STARTED indicates that the trip has begun.
- COMPLETED indicates that the trip has finished.
- CANCELLED indicates that the trip was cancelled.

The lifecycle validation process checks whether the events follow a valid business sequence.

For example, a trip with a COMPLETED event but no valid STARTED event should be flagged for investigation.

Late-arriving or out-of-order events should be handled using their event timestamps rather than simply relying on their arrival order.

---

## 10. Trip Metrics and Analytical Calculations

After reconstructing the trip lifecycle, important operational metrics can be calculated.

### 10.1 Trip Duration

Trip duration represents the total time taken to complete a trip.

Formula:

```text
Trip Duration = Completion Time - Start Time
```

### 10.2 Pickup Waiting Time

Pickup waiting time measures how long a passenger waits after the driver arrives.

Formula:

```text
Pickup Waiting Time = Trip Start Time - Driver Arrival Time
```

### 10.3 Vehicle Utilisation

Vehicle utilisation measures how much of the available operating time a vehicle spends serving trips.

Formula:

```text
Vehicle Utilisation =
(Total Active Trip Time / Available Operating Time) × 100
```

This calculation requires reliable vehicle availability or operating-time information. If that information is not included in the dataset, the limitation must be documented.

### 10.4 Operational Summary

The mart layer can provide information such as:

- Total number of trips.
- Completed trips.
- Cancelled trips.
- Average trip duration.
- Average pickup waiting time.
- Invalid trip-event sequences.
- Vehicle utilisation, where the required information is available.

---

## 11. Testing and Validation Strategy

The warehouse module should be tested using different scenarios to verify the correctness of data loading, transformation, and lifecycle reconstruction.

| Test Scenario | Expected Result |
|---|---|
| Valid source records | Loaded into the correct raw tables |
| Missing required values | Identified during validation |
| Duplicate trip records | Detected by duplicate checks |
| Invalid timestamps | Flagged during validation |
| New incoming records | Inserted through MERGE |
| Existing matching records | Updated through MERGE when applicable |
| Out-of-order trip events | Ordered using event timestamps |
| Missing lifecycle stage | Flagged as incomplete |
| Invalid event sequence | Identified for investigation |
| Valid completed trip | Trip duration calculated using timestamps |

The actual results should be verified through BigQuery query outputs and attached as evidence.

---

## 12. Challenges and Solutions

### Challenge 1 – Understanding the Different Dataset Structures

The project contains several types of mobility data, and each dataset has its own structure and purpose.

**Solution:** Understand the schemas and relationships between trips, GPS events, stream events, and payments before designing warehouse tables.

### Challenge 2 – Reconstructing Trip Lifecycles

Trip lifecycle information is spread across multiple event records. Events may also arrive out of order.

**Solution:** Group records using trip identifiers, order them by event timestamps, and validate the event sequence.

### Challenge 3 – Handling Duplicate and Invalid Records

Duplicate and invalid records can affect analytical results.

**Solution:** Apply SQL-based validation and cleaning operations before creating refined tables.

### Challenge 4 – Incremental Data Processing

Reloading all source records whenever new data arrives can be inefficient.

**Solution:** Use BigQuery MERGE to insert new records and update existing records based on suitable matching keys.

### Challenge 5 – Query Performance

Queries may process unnecessary data when working with larger tables.

**Solution:** Apply appropriate partitioning, clustering, and SQL filtering techniques.

---

## 13. Integration with Other Team Members

My module connects the data foundation, event processing, and analytics layers of the project.

**Pujitha – Cloud Storage & Data Foundation**

Provides organised source data, schemas, and validation rules that support warehouse loading.

**Trisha – Streaming & Event Processing**

Provides processed trip and mobility events that can be used for trip lifecycle reconstruction.

**Kaviya – Payment Reconciliation & Analytics**

Uses the refined warehouse tables and trip information to reconcile payments, calculate revenue, and generate operational KPIs.

The BigQuery warehouse acts as the central analytical layer connecting these modules.

---

## 14. Expected Deliverables

The expected deliverables for my assigned module are:

1. BigQuery warehouse architecture.
2. Raw, refined, and mart dataset design.
3. BigQuery table creation SQL scripts.
4. Source data loading implementation.
5. SQL data-cleaning scripts.
6. Incremental processing using MERGE.
7. Partitioning and clustering design.
8. Trip lifecycle reconstruction logic.
9. Trip duration and pickup waiting time calculations.
10. Vehicle utilisation analysis, subject to available fields.
11. Invalid lifecycle sequence identification.
12. Query results and testing evidence.

---

## 15. Learning Outcomes

Through this module, I developed an understanding of Google BigQuery and its role in building a cloud data warehouse.

I learned the importance of separating data into raw, refined, and mart layers, and how SQL transformations help convert source records into structured analytical information.

I also gained knowledge of MERGE operations, partitioning, clustering, event timestamps, and trip lifecycle reconstruction.

The project helped me understand how multiple datasets can be connected to reconstruct business events and calculate useful operational metrics.

---

## 16. Conclusion

The BigQuery Warehouse and Trip Lifecycle module forms the central analytical storage layer of the Real-Time Mobility Intelligence & BigQuery Analytics Platform.

By designing a structured warehouse, loading source data, applying SQL transformations, supporting incremental updates, and reconstructing trip lifecycles, this module converts raw mobility information into meaningful analytical outputs.

The module also supports the other team members by providing structured trip and payment information for reconciliation, revenue analysis, and operational reporting.

Overall, this work demonstrates how Google BigQuery and SQL can be used to build a reliable and organised data warehouse for mobility intelligence.
