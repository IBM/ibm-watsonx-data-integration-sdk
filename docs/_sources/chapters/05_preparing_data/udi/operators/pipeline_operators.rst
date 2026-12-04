.. _preparing_data__udi__operators__pipeline:

Pipeline Operators
==================

The following table lists commonly used operator types grouped by category. Additional types
may be available depending on your environment — use
:py:attr:`UDIFlow.operators_metadata <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.operators_metadata>`
to discover the full current list dynamically.

+----------------------------------+---------------------------+---------------------------------------------+
| Operator type                    | Category                  | Purpose                                     |
+==================================+===========================+=============================================+
| ``ingest_cpd_assets``            | Ingest                    | Ingest assets from Cloud Pak for Data       |
+----------------------------------+---------------------------+---------------------------------------------+
| ``ingest_cpd_connections``       | Ingest                    | Ingest data via CPD connections             |
+----------------------------------+---------------------------+---------------------------------------------+
| ``ingest_document_set``          | Ingest                    | Ingest from a document set                  |
+----------------------------------+---------------------------+---------------------------------------------+
| ``extract_cpd``                  | Extract                   | Extract content from CPD assets             |
+----------------------------------+---------------------------+---------------------------------------------+
| ``extract_json``                 | Extract                   | Extract content from JSON assets            |
+----------------------------------+---------------------------+---------------------------------------------+
| ``chunker``                      | Transform                 | Split documents into chunks                 |
+----------------------------------+---------------------------+---------------------------------------------+
| ``user_code``                    | Transform                 | Run custom Python transformation code       |
+----------------------------------+---------------------------+---------------------------------------------+
| ``merge``                        | Transform                 | Recombine branched document streams         |
+----------------------------------+---------------------------+---------------------------------------------+
| ``doc_quality``                  | Quality                   | Score and filter documents by quality       |
+----------------------------------+---------------------------+---------------------------------------------+
| ``lang_detect``                  | Quality                   | Detect the language of documents            |
+----------------------------------+---------------------------+---------------------------------------------+
| ``pii_and_hap_extract_redact``   | Quality                   | Detect and redact PII / HAP content         |
+----------------------------------+---------------------------+---------------------------------------------+
| ``sql_filter``                   | Quality                   | Filter documents using SQL expressions      |
+----------------------------------+---------------------------+---------------------------------------------+
| ``readability``                  | Quality                   | Score document readability                  |
+----------------------------------+---------------------------+---------------------------------------------+
| ``redaction``                    | Quality                   | Redact sensitive content                    |
+----------------------------------+---------------------------+---------------------------------------------+
| ``embeddings``                   | Embeddings                | Generate text embeddings                    |
+----------------------------------+---------------------------+---------------------------------------------+
| ``branching``                    | Functional                | Route documents through conditional paths   |
+----------------------------------+---------------------------+---------------------------------------------+
| ``milvusdb_cp4d``                | Storage / Vector DB       | Store embeddings in Milvus                  |
+----------------------------------+---------------------------+---------------------------------------------+
| ``elasticsearch``                | Storage / Vector DB       | Store data in Elasticsearch                 |
+----------------------------------+---------------------------+---------------------------------------------+
| ``opensearch``                   | Storage / Vector DB       | Store data in OpenSearch                    |
+----------------------------------+---------------------------+---------------------------------------------+
| ``postgresqldb``                 | Storage / Vector DB       | Store data in PostgreSQL                    |
+----------------------------------+---------------------------+---------------------------------------------+
| ``astradb``                      | Storage / Vector DB       | Store data in AstraDB                       |
+----------------------------------+---------------------------+---------------------------------------------+
| ``databricks``                   | Storage / Vector DB       | Store data in Databricks                    |
+----------------------------------+---------------------------+---------------------------------------------+
| ``document_set``                 | Storage                   | Write to a document set                     |
+----------------------------------+---------------------------+---------------------------------------------+

For detailed information about branching and merging, see :ref:`preparing_data__udi__branching_and_merging`.
