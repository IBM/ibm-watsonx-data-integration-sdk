.. _preparing_data__udi__operators__discovering:

Discovering Operators
=====================

Use the
:py:attr:`UDIFlow.operators_metadata <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.operators_metadata>`
property to retrieve metadata for all operators available in your environment.
Each entry is an
:py:class:`~ibm_watsonx_data_integration.services.udi.models.operator_model.OperatorMetadata`
object that describes the operator's type, category, parameters, and the output features it
produces.

.. skip: start

.. code-block:: python

    >>> all_metadata = my_flow.operators_metadata.get_all()
    >>> [m.operator_type for m in all_metadata]
    ['ingest_cpd_assets', 'extract_cpd', 'chunker', ...]
    >>> ingest_meta = my_flow.operators_metadata.get(operator_type='ingest_cpd_assets')
    >>> ingest_meta.category
    'Ingest'
    >>> list(ingest_meta.attributes.keys())
    ['data_assets', 'input_assets', ...]

.. skip: end

Use the :py:class:`~ibm_watsonx_data_integration.services.udi.models.operator_types.OperatorType`
enum to reference operator types by name instead of raw strings:

.. skip: start

.. code-block:: python

    >>> from ibm_watsonx_data_integration.services.udi.models.operator_types import OperatorType
    >>> flow.add_operator(OperatorType.CHUNKER, chunk_size=1000, chunk_overlap=100)
    BaseOperator(type='chunker', ...)

.. skip: end
