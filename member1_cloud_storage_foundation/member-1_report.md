# PROJECT REPORT – DAY 09 GCP DATA ENGINEERING HACKATHON

## Real-Time Mobility Intelligence & BigQuery Analytics Platform

**Team Member:** Pujitha  
**Role:** Member 1 – Cloud Storage & Data Foundation

### 1. Project Overview

The project focuses on developing a Real-Time Mobility Intelligence and BigQuery Analytics Platform to process and analyse mobility-related data such as trips, GPS events, payments, vehicles, drivers, and service incidents. The platform aims to establish a reliable data foundation that supports downstream event processing, data warehousing, payment reconciliation, and analytics.

My responsibility was to focus on the cloud storage and data foundation layer, which acts as the starting point for the complete data pipeline.

### 2. Objectives

The main objectives of this module were to:

- Organise the common mobility dataset into a structured storage layout.
- Establish separate locations for raw, quarantined, and curated data.
- Understand and define the structure of CSV and JSON datasets.
- Identify invalid records, missing values, and incorrect data formats.
- Validate important fields such as trip IDs, timestamps, and GPS coordinates.
- Define data contracts to maintain consistency across team modules.
- Understand appropriate access permissions and storage management.

### 3. Dataset Description

The common CityPulse synthetic dataset contains multiple mobility-related data files:

- 100 trip records.
- 302 GPS events.
- 423 stream events.
- 61 payment records.
- 20 vehicle records.
- 20 driver records.
- 5 service incident records.

The dataset also contains intentional data-quality scenarios such as duplicate records, invalid values, orphan records, and late-arriving events. These cases help evaluate the reliability of the data pipeline.

### 4. Technical Architecture

The data foundation is designed around Google Cloud Storage.

The proposed storage structure is:

```text
citypulse-data/
│
├── raw/
│   ├── trips/
│   ├── gps_events/
│   ├── stream_events/
│   ├── payments/
│   ├── vehicles/
│   ├── drivers/
│   └── incidents/
│
├── quarantine/
│   └── rejected_records/
│
└── curated/
    └── validated_records/
```

The raw folder preserves the original source data. The quarantine folder stores records that fail validation, while the curated folder contains records that pass the required validation checks.

### 5. Technical Implementation

The module follows a structured data preparation and validation approach.

First, the common dataset is organised according to its business entities. Each dataset is examined to understand its columns, data types, identifiers, and relationships.

Next, data contracts are defined to establish expected fields and formats. For example, trip records should contain valid trip identifiers and timestamps, while GPS records should contain valid latitude and longitude values.

Data validation includes checking for:

- Missing or null identifiers.
- Duplicate trip and event identifiers.
- Invalid timestamp formats.
- Latitude values outside the range of -90 to 90.
- Longitude values outside the range of -180 to 180.
- Records containing unexpected or missing fields.

Records that fail validation are directed to the quarantine area with appropriate rejection reasons. Valid records are prepared for downstream processing.

Access permissions are also considered so that team members and pipeline components can access only the storage resources required for their responsibilities.

### 6. Testing and Validation Approach

The data foundation module is designed to be tested using both valid and intentionally invalid dataset records.

The testing scenarios include checking valid trip records, missing identifiers, duplicate records, incorrect timestamps, invalid GPS coordinates, and malformed input data.

The expected result is that valid records remain available for further processing, while invalid records are separated with identifiable rejection reasons.

### 7. Challenges and Solutions

One of the main challenges is maintaining consistency across different CSV and JSON datasets. Different files may contain different field structures and data types.

This is addressed by documenting expected schemas and defining common field names and data contracts.

Another challenge is handling invalid records without losing the original source information. A separate quarantine location helps preserve rejected records for investigation and correction.

### 8. Contribution to the Overall Project

The data foundation module provides the starting point for the complete platform. The organised storage structure and validation rules support Trisha's event-processing module, Twinkle's BigQuery warehouse, and Kaviya's payment reconciliation and analytics module.

### 9. Learning Outcomes

Through this module, I gained an understanding of Google Cloud Storage, structured data organisation, CSV and JSON schemas, data contracts, data validation, quarantine handling, and cloud access management.

I also learned why a reliable data foundation is essential for building a scalable and trustworthy data engineering pipeline.

### 10. Conclusion

The Cloud Storage and Data Foundation module establishes the structure and quality requirements for the CityPulse mobility platform. By organising source data, defining schemas, and identifying invalid records, this module helps ensure that downstream processing and analytics operate on consistent and reliable data.
