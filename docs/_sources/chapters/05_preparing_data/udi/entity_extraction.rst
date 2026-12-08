.. _preparing_data__udi__entity_extraction:

Entity Extraction
=================

Use the ``extract_cpd`` operator to extract document content and entities. Entity extraction is
configured as part of a UDI flow, after an ingest operator and before downstream operators that
use the extracted fields.

Enable Entity Extraction
~~~~~~~~~~~~~~~~~~~~~~~~

Set ``extract_entity=True`` when adding the extractor. The following example extracts content and
entities from assets already available in the project, then saves the flow definition.

.. skip: start

.. code-block:: python

    >>> flow = project.create_flow(name='Extract invoice entities', flow_type='udi')
    >>> flow.add_operator('ingest_cpd_assets', data_assets=asset_ids)
    <BaseOperator(type='ingest_cpd_assets', ...)>
    >>> extractor = flow.add_operator(
    ...     'extract_cpd',
    ...     name='Extract entities',
    ...     ocr_mode='disabled',
    ...     extract_entity=True,
    ...     extract_schema=False,
    ... )
    >>> project.update_flow(flow)
    <Response [200]>

.. skip: end

Use :ref:`preparing_data__udi__operators__discovering` to inspect the ``extract_cpd`` metadata in
your environment before configuring additional extraction options.

Document Classes
~~~~~~~~~~~~~~~~

Document classes are configured through the extractor's ``document_classes`` field. The supported
class identifiers and the required value shape are service-provided, so retrieve the
``extract_cpd`` metadata before setting them:

.. skip: start

.. code-block:: python

    >>> extract_metadata = flow.operators_metadata.get(operator_type='extract_cpd')
    >>> extract_metadata.attributes['document_classes']
    {'type': 'array', 'default': []}
    >>> extractor.document_classes = document_classes
    >>> project.update_flow(flow)
    <Response [200]>

.. skip: end

Document Class Upload Availability
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The SDK does not currently expose a public API for uploading or managing document classes. Create
or upload document classes through the service UI, then configure the resulting values on
``extract_cpd`` when the service exposes them in the operator metadata. This limitation is
intentional in the documentation: no upload method is shown because one is not currently part of
the public SDK.

.. TODO: When document-class management becomes available through a supported service API, extend
   this section with a create/upload/list/delete workflow and runnable examples.

Inspecting Extraction Results
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

After a run, use :ref:`preparing_data__udi__execution_logs` to confirm that the extractor
completed and to inspect its output columns. The execution log reports operator status, document
counts, output column names, and errors.

To inspect records produced by an operator, use
:py:meth:`UDIFlow.peekin() <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.peekin>`.
Refresh the flow after saving it, then pass the generated node label shown in the saved flow or UI.
The value is not necessarily the same as the name supplied to ``add_operator()``.

.. skip: start

.. code-block:: python

    >>> saved_flow = project.flows.get(flow_id=flow.flow_id)
    >>> output = saved_flow.peekin(
    ...     operator_name='<saved extract-node label>',
    ...     job_id=job.job_id,
    ...     job_run_id=job_run.job_run_id,
    ...     limit=10,
    ... )
    >>> output
    [{'id': '...', 'name': 'document.pdf', 'content': '...', 'doc_id_hash': '...', ...}, ...]

.. skip: end
