## 5. End-to-End System Architecture & Workflow

The following architecture represents the complete mobility data engineering pipeline, from source data ingestion to final analytics and monitoring.

```mermaid
flowchart TD
    A["Mobility Data Sources<br/>Trips | GPS | Payments | Vehicles | Drivers | Incidents"]

    A --> B["Data Ingestion"]

    B --> C["Batch Ingestion<br/>Cloud Storage"]
    B --> D["Streaming Ingestion<br/>Pub/Sub"]

    C --> E["Data Validation & Contracts<br/>Member 1"]
    D --> F["Stream Processing<br/>Dataflow / Apache Beam<br/>Member 2"]

    F --> E

    E --> G{"Data Valid?"}

    G -->|No| H["Quarantine Storage<br/>Invalid Records"]
    G -->|Yes| I["BigQuery Raw Layer<br/>Member 3"]

    I --> J["Refined Layer<br/>Cleaning & Transformation"]
    J --> K["Data Mart Layer"]

    K --> L["Trip Lifecycle Modelling<br/>Member 3"]
    K --> M["Payment Reconciliation<br/>Member 4"]

    L --> N["Mobility Analytics & KPIs"]
    M --> N

    N --> O["Operational Reports & Dashboards"]

    P["Monitoring, Logging & Cost Optimisation<br/>Member 4"] -.-> F
    P -.-> I
    P -.-> N

    Q["Project Coordination & Integration<br/>Member 1"] -.-> I
    Q -.-> O
```

### Workflow Explanation

1. Mobility data is collected from trips, GPS, payments, vehicles, drivers and incidents.
2. Batch data enters Cloud Storage and streaming events enter Pub/Sub.
3. Member 1 establishes common data contracts and validation standards.
4. Member 2 processes streaming events using Dataflow / Apache Beam.
5. Invalid records are routed to quarantine.
6. Valid records enter the BigQuery raw layer.
7. Data is cleaned and transformed into refined and mart layers.
8. Member 3 implements trip lifecycle modelling.
9. Member 4 performs payment reconciliation and analytics.
10. Final KPIs and reports are generated, with monitoring and logging supporting the pipeline.
11. Member 1 coordinates the overall integration.

**Result:** One integrated Real-Time Mobility Intelligence and BigQuery Analytics Platform.
