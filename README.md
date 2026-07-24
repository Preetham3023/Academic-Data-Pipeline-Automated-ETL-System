## Academic Data Pipeline — Automated ETL System with AWS & Python
**Personal Project**

Designed and built an ETL pipeline for an academic research initiative, automating ingestion, transformation, and storage of external data sourced via REST APIs.

### Architecture & Modeling Decisions
- Implemented a **layered storage structure** (raw → staging → processed) following data lake best practices — the same raw/staging/marts pattern dbt projects are organized around, applied here at the storage-layer instead of the transformation-layer
- Built **idempotent upserts** so re-running the pipeline never created duplicate records — a core requirement for any pipeline feeding into a warehouse that downstream BI/reporting depends on
- Handled paginated REST API extraction with **cursor-based pagination** and **exponential backoff retry logic**, ensuring reliable ingestion under rate limits and transient failures

### Tech Stack
Python · SQL · PostgreSQL · AWS S3 · AWS Lambda · AWS RDS · Amazon EventBridge · AWS CloudWatch · REST APIs

### Production Path
The processed layer here is effectively a pre-dbt staging area — a natural next step would be layering **dbt models on top of the PostgreSQL/RDS processed tables** to build tested, documented marts instead of leaving transformation logic in Python scripts.


## Author

Shiva Miyyapuram
