.. _preparing_data__udi__flows:

Flows
=====

UDI (Unstructured Data Integration) flows provide a Python-based orchestration framework for data integration pipelines.
Unlike traditional batch or streaming flows, UDI flows use a declarative pipeline definition with operators that are executed by a Python orchestrator.

The SDK provides the following functionality to interact with UDI flows:

* Creating a flow
* Retrieving flows
* Updating a flow
* Duplicating a flow
* Deleting a flow
* Running jobs

Prerequisites
~~~~~~~~~~~~~

To run a UDI job, the project must be associated with a watsonx.ai Runtime service. Also ensure
the project can access the data assets, connections, and destination services used by the flow.

The following setup snippet associates a watsonx.ai Runtime service with a project using
:py:meth:`Project.associate_service() <ibm_watsonx_data_integration.cpd_models.project_model.Project.associate_service>`.
Run it once before creating UDI jobs.

.. skip: start

.. code-block:: python

    >>> service = platform.service_instances.get(name='watsonx.ai Runtime-hv')
    >>> my_project.associate_service(service)
    <Response [200]>

    >>> # Or pass compute_type explicitly
    >>> from ibm_watsonx_data_integration.cpd_models.service_model import ComputeType
    >>> my_project.associate_service(service, compute_type=ComputeType.MACHINE_LEARNING)
    <Response [200]>

.. skip: end

UDI Flow Lifecycle
~~~~~~~~~~~~~~~~~~

A UDI flow defines the end-to-end data processing pipeline for unstructured data. A flow consists of a sequence of connected operators that ingest, process, enrich, and persist data. While every flow starts with an **Ingest** operator followed by an **Extract** operator, the remaining pipeline is determined by the use case.

The typical lifecycle for building and executing a UDI flow is:

1. **Create a flow**
   Create an empty UDI flow by specifying a name, description, and ``flow_type='udi'``.

2. **Build the pipeline**
   Add the required operators to the flow. Every flow begins with **Ingest** and **Extract** operators. You can then add additional processing operators such as chunking, transformation, enrichment, branching, embeddings, and destination operators based on your workflow.

3. **Configure operators**
   Configure each operator with the required properties, including project assets, connections, runtime parameters, and destination settings.

4. **Save the flow**
   Persist the completed flow definition by calling ``Project.update_flow()``. The saved flow can be reused across multiple executions.

5. **Create and run a job**
   Create a job that references the saved flow and execute it. Jobs provide the runtime context for processing data while reusing the same flow definition.

Quickstart: Build and Run a Document-Enrichment Flow
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The following example creates a minimal flow, adds a document-processing path, saves it, and
starts a job. Use :ref:`preparing_data__udi__operators__discovering` to confirm that these operator types are
available in your environment.


.. note::
    If your source data resides in an external storage system, use the ``ingest_cpd_connections``
    operator instead of ``ingest_cpd_assets``. For details on creating and managing connection
    assets, see :ref:`preparing_data__connections`.

.. skip: start

.. code-block:: python

    >>> flow = project.create_flow(
    ...     name='Document enrichment',
    ...     description='Extract, chunk, and embed project documents',
    ...     flow_type='udi',
    ... )

    >>> flow.add_operator('ingest_cpd_assets', data_assets=asset_ids)
    <BaseOperator(type='ingest_cpd_assets', ...)>

    >>> flow.add_operator('extract_cpd')
    <BaseOperator(type='extract_cpd', ...)>

    >>> flow.add_operator('chunker', chunk_size=1000, chunk_overlap=100)
    <BaseOperator(type='chunker', ...)>

    >>> flow.add_operator('embeddings')
    <BaseOperator(type='embeddings', ...)>

    >>> project.update_flow(flow)
    <Response [200]>

    >>> job = project.create_job(flow=flow, name='Document enrichment run')
    >>> job_run = job.start()
    >>> job_run.state
    'Running'

.. skip: end

For a complete flow that includes a destination operator, choose the target's required settings
from its metadata before adding it. The operator metadata is the source of truth because
available operators and parameters depend on the environment.

.. _preparing_data__udi__flows__creating_a_flow:

Creating a Flow
~~~~~~~~~~~~~~~
In the UI, you can create a flow by navigating to Assets -> New asset -> Create an unstructured data flow.



.. image:: /_static/images/flows/create_udi_flow.png
    :alt: Screenshot of the flow creation page.
    :align: center
    :width: 100%



UDI flows are created by first creating an empty flow, then adding operators using the
:py:meth:`UDIFlow.add_operator() <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.add_operator>`
method.

In the SDK, you can create a UDI flow from a :py:class:`~ibm_watsonx_data_integration.cpd_models.project_model.Project` object using the
:py:meth:`Project.create_flow() <ibm_watsonx_data_integration.cpd_models.project_model.Project.create_flow>` method.
You must specify ``flow_type='udi'``.

.. skip: start

.. code-block:: python

    >>> new_flow = project.create_flow(name='My UDI flow', description='optional description', flow_type='udi')
    >>> new_flow
    UDIFlow(name='My UDI flow', description='optional description', flow_id=..., pipeline_details=...)

.. skip: end

After creating a flow, you can add operators to build your data integration pipeline.

.. note::
    After adding operators, you must call :py:meth:`Project.update_flow() <ibm_watsonx_data_integration.cpd_models.project_model.Project.update_flow>`
    to save the changes to the server.

.. tip::
    Call :py:meth:`UDIFlow.get_metadata() <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.get_metadata>`
    or use :ref:`preparing_data__udi__operators__discovering` before coding against an operator.
    This avoids relying on operator types or fields that are unavailable in the target environment.

.. _preparing_data__udi__flows__retrieving_flows:

Retrieving Flows
~~~~~~~~~~~~~~~~

UDI flows can be retrieved through a :py:class:`~ibm_watsonx_data_integration.cpd_models.project_model.Project` object using the
:py:attr:`Project.flows <ibm_watsonx_data_integration.cpd_models.project_model.Project.flows>` property.
To retrieve only UDI flows, use the :py:meth:`Project.flows.get_all() <ibm_watsonx_data_integration.common.models.CollectionModel.get_all>` method with ``flow_type='udi'``.

.. skip: start

.. code-block:: python

    >>> project.flows
    [...]

    >>> udi_flows = project.flows.get_all(flow_type='udi')
    >>> udi_flows
    [..., UDIFlow(name='My UDI flow', description='optional description', flow_id=..., pipeline_details=...), ...]

    >>> my_flow = project.flows.get(name='My UDI flow')
    >>> my_flow.name
    'My UDI flow'

.. skip: end

.. _preparing_data__udi__flows__updating_a_flow:

Updating a Flow
~~~~~~~~~~~~~~~

You can update a UDI flow's name and description using the :py:meth:`Project.update_flow() <ibm_watsonx_data_integration.cpd_models.project_model.Project.update_flow>` method.

.. skip: start

.. code-block:: python

    >>> new_flow.name = 'Updated UDI Flow Name'
    >>> new_flow.description = 'Updated description'
    >>> response = project.update_flow(new_flow)
    >>> response.status_code
    200

.. skip: end

.. _preparing_data__udi__flows__duplicating_a_flow:

Duplicating a Flow
~~~~~~~~~~~~~~~~~~

You can create a copy of an existing UDI flow using the project's ``duplicate_flow()`` method.
This creates a new flow with the same pipeline definition but with a new name and description.

.. skip: start

.. code-block:: python

    >>> udi_flow = project.flows.get(name='My UDI flow')
    >>> duplicated_flow = project.duplicate_flow(udi_flow, name='Copy of My Flow', description='Duplicated flow for testing')
    >>> duplicated_flow.name
    'Copy of My Flow'
    >>> project.delete_flow(duplicated_flow)
    <Response [...]>

.. skip: end

.. note::
    The ``duplicate_flow()`` method creates a copy of the flow by fetching its complete definition from the API and creating a new flow with the same configuration.

.. _preparing_data__udi__flows__deleting_a_flow:

Deleting a Flow
~~~~~~~~~~~~~~~

To delete a UDI flow, use the :py:meth:`Project.delete_flow() <ibm_watsonx_data_integration.cpd_models.project_model.Project.delete_flow>` method.

.. skip: start

.. code-block:: python

    >>> response = project.delete_flow(new_flow)
    >>> response.status_code in (200, 204)
    True

.. skip: end

.. _preparing_data__udi__flows__running_jobs:

Running Jobs
~~~~~~~~~~~~

UDI flows can be executed as jobs. Create and run a job using the :py:meth:`Project.create_job() <ibm_watsonx_data_integration.cpd_models.project_model.Project.create_job>` method.

.. skip: start

.. code-block:: python

    >>> job = project.create_job(flow=new_flow, name='My UDI Job', description='Process data with UDI pipeline')
    >>> job
    Job(..., name='My UDI Job', job_id=...)

    >>> job_run = job.start()
    >>> job_run.state
    '...'

    >>> project.delete_job(job)
    <Response [...]>

.. skip: end

For operator configuration, see :ref:`preparing_data__udi__operators`.
For deployment and execution details, see :ref:`preparing_data__udi__deployment_spaces` and
:ref:`preparing_data__udi__execution_logs`.

.. _preparing_data__udi__flows__parameter_sets:

Parameter Sets and Local Parameters
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

UDI flows use the same project-level parameter sets as Batch and Streaming flows. Create, update,
and manage the parameter-set asset using :ref:`preparing_data__parameter_sets`; this section
covers only the UDI-specific step of wiring a parameter into an operator.

Using a Parameter Set in an Operator
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Associate an existing parameter set with the flow, then use ``parameter_set['parameter_name']``
as the operator value. The SDK converts this shorthand to the UDI parameter reference and records
the wiring when the flow is saved.

.. skip: start

.. code-block:: python

    >>> parameter_set = project.parameter_sets.get(name='udi_params')
    >>> my_flow.use_parameter_set(parameter_set)
    UDIFlow(...)

    >>> my_flow.add_operator(
    ...     'milvusdb_cp4d',
    ...     collection_name=parameter_set['collection_name'],
    ... )
    <BaseOperator(type='milvusdb_cp4d', ...)>

    >>> project.update_flow(my_flow)
    <Response [200]>

.. skip: end

``use_parameter_set()`` saves the association and creates the flow-to-parameter-set relationship.
The subsequent ``update_flow()`` saves the operator that references the parameter.

Using a Local Parameter in an Operator
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Local parameters belong only to one UDI flow. Declare the local parameter, then reference it with
the ``#local_parameter.<name>#`` token when configuring the operator.

.. skip: start

.. code-block:: python

    >>> from ibm_watsonx_data_integration.cpd_models.parameter_set_model import ParameterType
    >>>
    >>> my_flow.add_local_parameter(
    ...     parameter_type=ParameterType.Integer,
    ...     name='chunk_size',
    ...     value=1000,
    ...     description='Default chunk size for chunker operators',
    ... )
    UDIFlow(...)

    >>> my_flow.add_operator('chunker', chunk_size='#local_parameter.chunk_size#')
    <BaseOperator(type='chunker', ...)>

    >>> project.update_flow(my_flow)
    <Response [200]>

.. skip: end

Selecting Runtime Values
^^^^^^^^^^^^^^^^^^^^^^^^

Like Batch flows, UDI flows let you select a value set or change runtime values. These methods
change the in-memory flow used to create or start a job; they do not update the parameter-set asset
or persist a value in the flow UI.

.. skip: start

.. code-block:: python

    >>> my_flow.set_runtime_value_set(parameter_set_name='udi_params', value_set_name='production')
    UDIFlow(...)

    >>> my_flow.set_runtime_parameter_value(
    ...     parameter_set_name='udi_params',
    ...     parameter_name='collection_name',
    ...     value='staging_collection',
    ... )
    UDIFlow(...)

    >>> my_flow.set_runtime_local_parameter(local_parameter_name='chunk_size', value='500')
    UDIFlow(...)

.. skip: end

For a job-level or one-run override, pass a flat dictionary to ``runtime_parameters``. Use
``'parameter_set_name.parameter_name'`` for parameter-set values and the bare local-parameter
name for local values:

.. skip: start

.. code-block:: python

    >>> job = project.create_job(
    ...     flow=my_flow,
    ...     name='UDI Run',
    ...     runtime_parameters={'udi_params.collection_name': 'prod_collection'},
    ... )

    >>> job_run = job.start(runtime_parameters={'chunk_size': '2000'})

.. skip: end

.. _preparing_data__udi__flows__api_reference:

API Reference
~~~~~~~~~~~~~

For detailed API documentation, see:

* :py:class:`~ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow`
* :py:class:`~ibm_watsonx_data_integration.services.udi.api.flow_api.UDIFlowApiClient`
