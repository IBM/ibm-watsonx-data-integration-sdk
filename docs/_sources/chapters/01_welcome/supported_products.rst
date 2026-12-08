.. _supported_products:

Supported Products
==================

This SDK is designed to provide seamless connectivity across our data integration ecosystem. To ensure optimal performance and feature availability, please verify that your environment aligns with the supported platforms and versions listed below. This section outlines compatibility for both our SaaS offerings and on-premise deployments.

SaaS Support
~~~~~~~~~~~~

The SDK is fully supported across all global data centers and regional deployments where the following SaaS products are offered:

* watsonx.data integration

  * Streaming (StreamSets)
  * Batch (DataStage)
  * UDI (Unstructured Data Integration)
  * Orchestration Pipelines

* DataStage NextGen

On-Premise Support
~~~~~~~~~~~~~~~~~~

For on-premises deployments, the SDK is compatible with watsonx.data integration and DataStage NextGen on Cloud Pak for Data (CP4D). We currently support the following versions:

* watsonx.data integration (CP4D 5.4.0 and above)

  * Batch (DataStage)
  * Streaming (StreamSets)
  * UDI (Unstructured Data Integration)
  * Orchestration Pipelines

* DataStage NextGen (CP4D 5.0.0 and above)

.. note::
   **Connector Availability:** While the core SDK is compatible with all versions listed above, access to specific connectors may be limited on older versions of CP4D. We recommend using the latest version of CP4D to ensure access to the full suite of available data connectors and performance optimizations. Note that stage properties can change between DataStage versions; using a newer version of the SDK with an older version of DataStage may cause compatibility issues.
