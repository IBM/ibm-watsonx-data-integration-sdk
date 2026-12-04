.. _preparing_data__udi__execution_logs:

Execution Logs
==============

UDI exposes two complementary log sources after a job run: operator-level execution details and
platform job logs. Use the raw response when diagnosing a run; use the formatted property for a
concise operator-by-operator summary.

Raw Execution Stats
~~~~~~~~~~~~~~~~~~~

Use :py:meth:`UDIFlow.get_execution_logs() <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.get_execution_logs>`
to retrieve the full ``job_stats`` dictionary from the API. This includes per-operator node
statistics: status, start/end times, duration, document counts, column names produced by each
stage, and any error messages.

.. skip: start

.. code-block:: python

    >>> import json
    >>> logs = my_flow.get_execution_logs(run_id=job_run.job_run_id)
    >>> print(json.dumps(logs, indent=2))
    {
      'job_stats': {
        'job_id': '019f56d0-928b-7545-87c6-ab794b1e40da',
        'job_run_id': '019f56d0-a402-7137-979e-34ba39533571',
        'status': 'Completed',
        'start_time': 1783867967,
        'end_time': 1783868035,
        'duration': 68,
        'total_docs': 2,
        'processed_docs': 2,
        'completed_docs': 2,
        'node_stats': {
          'c27523b0-...': {
            'name': 'Data assets 1',
            'node_status': 'Completed',
            'time_taken': 1,
            'col_names': ['id', 'name', 'size', 'created_time', 'modified_time',
                          'ingest_type', 'document_format', 'path'],
            'docs_completed_count': 2,
            'node_metadata': {
              'failed_docs': [],
              'skipped_docs': [],
              'processed_docs': 2,
              'documents_in_scope': 2
            },
            'error': ''
          },
          '03f3cf51-...': {
            'name': 'Extract 2',
            'node_status': 'Completed',
            'time_taken': 17,
            'col_names': ['id', 'name', 'size', 'created_time', 'modified_time',
                          'ingest_type', 'document_format', 'path',
                          'content', 'pages_processed', 'doc_id_hash'],
            'docs_completed_count': 2,
            'failed_docs': [],
            'error': ''
          }
        }
      }
    }

.. skip: end

Every executed operator has an entry in ``node_stats``. The raw response preserves the detail
returned by the service, including optional node and job log lines.

Job Run Metrics
~~~~~~~~~~~~~~~

For a concise run-level summary, use :py:attr:`JobRun.metrics
<ibm_watsonx_data_integration.cpd_models.job_model.job_model.JobRun.metrics>`. UDI job metrics
include the run duration, document counts, and the per-operator ``node_stats`` collection.

.. skip: start

.. code-block:: python

    >>> metrics = job_run.metrics
    >>> metrics
    UDIJobRunMetrics(processed_docs=2, failed_docs_count=0, documents_in_scope=2, skipped_docs_count=0, duration=68, node_count=5)
    >>> metrics.processed_docs
    2
    >>> metrics.node_stats['<node-id>'].time_taken
    17

.. skip: end

Log Coverage
~~~~~~~~~~~~

The following information is available when the UDI service includes it in the execution-log
response:

.. list-table::
  :header-rows: 1

  * - Information
    - Where to inspect it
  * - Execution order
    - Top-level ``node_sequence``
  * - Operator state and time
    - ``node_stats[*].node_status``, ``start_time``, ``end_time``,
      and ``time_taken``
  * - Document counts
    - Node and job statistics, including completed, failed,
      and skipped documents
  * - Failed documents
    - ``node_stats[*].node_metadata.failed_docs``
  * - Output schema
    - ``node_stats[*].col_names``
  * - Errors and log lines
    - ``error``, node ``log_lines`` or ``logs``, and top-level
      ``log_lines`` or ``logs``

The SDK formats the available operator states, errors, failed-document lists, and service log
lines in :py:attr:`JobRun.execution_logs
<ibm_watsonx_data_integration.cpd_models.job_model.job_model.JobRun.execution_logs>`. It does not
invent or reproduce UI-only diagnostics. Use
:py:meth:`UDIFlow.get_execution_logs()
<ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.get_execution_logs>` when
you need the complete, unformatted service response. Use
:py:meth:`UDIFlow.peekin() <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.peekin>`
to inspect output records for a named operator.

Human-Readable Execution Logs
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For a formatted, line-by-line summary, use the
:py:attr:`JobRun.execution_logs <ibm_watsonx_data_integration.cpd_models.job_model.job_model.JobRun.execution_logs>`
property on the job run. This parses the same ``job_stats`` response into one line per operator
node:

.. skip: start

.. code-block:: python

    >>> for line in job_run.execution_logs:
    ...     print(line)
    [Data assets 1] status=Completed
    [Extract 2] status=Completed
    [Chunking 3] status=Completed
    [PII and HAP Annotator 4] status=Completed
    [Embeddings 5] status=Completed

.. skip: end

If a node has failures, the line includes ``failed_docs_count=N`` and ``error=<message>``. When
the service returns failed-document IDs or operator log lines, the formatted output includes those
details on following lines.

Troubleshooting a Failed Run
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Start with the formatted logs to identify the failed operator, then inspect its raw ``node_stats``
entry for the full error and the affected documents. This keeps the investigation focused on the
first failing stage rather than downstream operators that were never run.

.. skip: start

.. code-block:: python

    >>> logs = flow.get_execution_logs(run_id=job_run.job_run_id)
    >>> node_stats = logs['job_stats']['node_stats']
    >>> failed_nodes = [
    ...     (node_id, details)
    ...     for node_id, details in node_stats.items()
    ...     if details['node_status'] != 'Completed'
    ... ]
    >>> for node_id, details in failed_nodes:
    ...     print(details['name'], '-', details['error'])
    Extract 2 - Unable to process encrypted document

.. skip: end

For a failed destination operator, also verify that its connection and any required project
settings are available to the job. For an input-specific failure, use
``node_metadata.failed_docs`` from the same node entry to identify documents to correct or
exclude.

Platform Job Logs
~~~~~~~~~~~~~~~~~

In addition to execution logs, standard CPD platform-level runtime log lines are available via
:py:attr:`JobRun.logs <ibm_watsonx_data_integration.cpd_models.job_model.job_model.JobRun.logs>`:

.. skip: start

.. code-block:: python

    >>> for line in job_run.logs:
    ...     print(line)

.. skip: end
