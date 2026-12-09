---
type: "beyond-the-guide"
related_subtopics: ["6.3", "6.4"]
---

# ETL and Change Data Capture for RAG

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [6.3 ETL Pipelines for Enterprise Data](../Knowledge%20Integration%20and%20Data%20Handling/ETL%20Pipelines%20for%20Enterprise%20Data.md) · [6.4 Data Quality, Augmentation, and Preprocessing](../Knowledge%20Integration%20and%20Data%20Handling/Data%20Quality%2C%20Augmentation%2C%20and%20Preprocessing.md)

## Batch vs change data capture
- **Batch ETL** re-reads sources on a schedule; simple, but data is stale between runs and full re-reads are expensive. *(general knowledge)*
- **Log-based CDC** reads the database's transaction log. Debezium, for example, is a set of Kafka Connect source connectors that turn each row-level change into an event on a Kafka topic, in the order the changes happened. *(Debezium overview)*
- Compared with polling or dual writes, log-based CDC captures **every** change (including **deletes**), with millisecond-range delay for MySQL or PostgreSQL, without frequent-polling CPU cost and without needing a "last updated" column. *(Debezium overview)*
- Connectors can mask sensitive columns and take an initial snapshot when old logs are gone. *(Debezium overview)*

## A RAG ingestion pipeline *(general knowledge)*
1. **Extract** from sources (databases via CDC, file shares, SaaS APIs).
2. **Parse and clean**: strip boilerplate, fix encoding, remove or mask PII.
3. **Chunk** with metadata (source, section, timestamp, permissions).
4. **Embed** with a pinned embedding-model version.
5. **Upsert** with stable IDs so reruns don't duplicate (idempotent).
6. **Delete** vectors when the source record is deleted — CDC delete events make this possible.
7. **Orchestrate and monitor** with a scheduler (e.g. Airflow), alerting on failures and freshness lag.

## Exam angle
- "Knowledge base must reflect database changes within seconds" → CDC, not nightly batch.
- "Stale answers after documents were deleted" → missing delete propagation.
- "Switched embedding model" → re-embed the whole corpus; vectors from different models aren't comparable.

## Sources

- [High level overview of Debezium (Red Hat build of Debezium docs)](https://docs.redhat.com/en/documentation/red_hat_build_of_debezium/2.1.4/html/debezium_user_guide/high-level-overview-of-debezium)
