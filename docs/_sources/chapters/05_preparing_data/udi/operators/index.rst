.. _preparing_data__udi__operators:

Operators
=========

Operators are the building blocks of an Unstructured Data Integration flow. Each operator
defines one step in the pipeline — from ingestion and extraction, through transformation and
quality filtering, to embedding generation and vector database storage.

Use this section to:

* Add, remove, and inspect operators on a flow
* Discover available operators and their parameters
* Review common pipeline operators
* Manage custom operators

.. toctree::
   :maxdepth: 1

   discovering_operators
   pipeline_operators
   custom_operators

.. _preparing_data__udi__operators__adding:

Adding Operators to a Flow
~~~~~~~~~~~~~~~~~~~~~~~~~~

Use
:py:meth:`UDIFlow.add_operator() <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.add_operator>`
to add an operator. Pass the operator type as the first argument, and any operator parameters
as keyword arguments. Operators are appended in the order they are added.

.. skip: start

.. code-block:: python

    >>> ingest_op = my_flow.add_operator('ingest_cpd_assets')
    >>> ingest_op.data_assets = ['asset-id-1', 'asset-id-2']
    >>> chunker_op = my_flow.add_operator('chunker', chunk_size=1000, chunk_overlap=200)
    >>> embeddings_op = my_flow.add_operator('embeddings')
    >>> project.update_flow(my_flow)
    <Response [200]>

.. skip: end

Configuring an Operator
~~~~~~~~~~~~~~~~~~~~~~~

The object returned by :py:meth:`UDIFlow.add_operator()
<ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.add_operator>` remains part
of the flow. Update its fields directly, then validate and save the flow. This follows the same
create-configure-save lifecycle used by stages in Batch and Streaming flows.

.. skip: start

.. code-block:: python

    >>> chunker = my_flow.add_operator('chunker', name='Chunk documents')
    >>> chunker.chunk_size = 1000
    >>> chunker.chunk_overlap = 100
    >>> validation = my_flow.validate()
    >>> validation['status']
    'SUCCESS'
    >>> project.update_flow(my_flow)
    <Response [200]>

.. skip: end

Use :ref:`preparing_data__udi__operators__discovering` before setting fields. Operator types and
their supported parameters are supplied by the UDI environment and can differ by deployment.

Configuring PII and HAP Redaction
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The SDK can list text-generation models available to the project for PII and HAP processing. Use
the returned model IDs to choose the model supported by your environment, then configure the
``pii_and_hap_extract_redact`` operator with the PII types and redaction behavior you need.

.. skip: start

.. code-block:: python

    >>> from ibm_watsonx_data_integration.services.udi.models import PIIType
    >>> model_ids = my_flow.get_pii_and_hap_models()
    >>> pii_operator = my_flow.add_operator(
    ...     'pii_and_hap_extract_redact',
    ...     name='Redact sensitive data',
    ...     pii_list=[PIIType.EMAIL_ADDRESS.value, PIIType.PHONE_NUMBER.value],
    ...     redaction=True,
    ...     hap_redaction=True,
    ... )
    >>> project.update_flow(my_flow)
    <Response [200]>

.. skip: end

Use the operator metadata to determine whether the UDI service exposes a model-selection field
in the current environment before passing a model ID to the operator.

.. note::
    For the ``ingest_cpd_assets`` operator, when ``data_assets`` is set to a list of asset IDs
    the SDK automatically fetches asset metadata (name, creation date) from the CP4D Assets API
    at update or validate time, and populates the ``input_assets`` parameter automatically.

You can also set parameters inline at the time of adding:

.. skip: start

.. code-block:: python

    >>> pii_op = my_flow.add_operator(
    ...     'pii_and_hap_extract_redact',
    ...     pii_types=['EmailAddress', 'PhoneNumber'],
    ...     action='redact'
    ... )

.. skip: end

.. _preparing_data__udi__operators__removing:

Removing Operators from a Flow
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Pass an operator instance to
:py:meth:`UDIFlow.remove_operator() <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.remove_operator>`
to remove it:

.. skip: start

.. code-block:: python

    >>> my_flow.remove_operator(embeddings_op)
    >>> project.update_flow(my_flow)
    <Response [200]>

.. skip: end

To remove all operators at once, use
:py:meth:`UDIFlow.clear_operators() <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.clear_operators>`:

.. skip: start

.. code-block:: python

    >>> my_flow.clear_operators()
    >>> project.update_flow(my_flow)
    <Response [200]>

.. skip: end

.. warning::
    Removing or clearing operators changes the in-memory flow only. Call
    :py:meth:`Project.update_flow() <ibm_watsonx_data_integration.cpd_models.project_model.Project.update_flow>`
    to persist the revised definition.

.. _preparing_data__udi__operators__inspecting:

Inspecting Operators on a Flow
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The :py:attr:`UDIFlow.operators <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.operators>`
property returns the operators currently on the flow as a collection:

.. skip: start

.. code-block:: python

    >>> for op in my_flow.operators:
    ...     print(repr(op))
    BaseOperator(type='ingest_cpd_assets')
    BaseOperator(type='chunker')
    BaseOperator(type='embeddings')

.. skip: end

Individual operator parameters are accessible as attributes:

.. skip: start

.. code-block:: python

    >>> chunker_op = my_flow.operators.get(operator_type='chunker')
    >>> chunker_op.chunk_size
    1000

.. skip: end

.. _preparing_data__udi__operators__api_reference:

API Reference
~~~~~~~~~~~~~

* :py:class:`~ibm_watsonx_data_integration.services.udi.models.operator_model.BaseOperator`
* :py:class:`~ibm_watsonx_data_integration.services.udi.models.operator_model.OperatorFactory`
* :py:class:`~ibm_watsonx_data_integration.services.udi.models.operator_model.OperatorMetadata`
* :py:class:`~ibm_watsonx_data_integration.services.udi.models.branch_model.BranchingOperator`
* :py:class:`~ibm_watsonx_data_integration.services.udi.models.branch_model.Branch`
* :py:class:`~ibm_watsonx_data_integration.services.udi.models.operator_types.OperatorType`
