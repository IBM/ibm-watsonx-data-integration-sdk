.. _preparing_data__examples:

Examples
========

This section provides practical, end-to-end examples demonstrating how to create and run data integration flows using the SDK.
Each example walks through the complete workflow, from authentication to job execution, helping you understand how different components work together in real-world scenarios.

.. contents:: In this section
   :local:
   :depth: 1

.. _preparing_data__examples__batch_flow:

Creating and Running a Batch Flow
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Here is an example of how to create and run a simple batch flow. The flow contains a Row Generator stage connected to a Peek stage. The following image shows what the flow looks like in the UI.

.. image:: /_static/images/flows/rowgen_peek.png
   :alt: Screenshot of the Rowgen Peek flow.
   :align: center
   :width: 100%


This example covers four steps:
   * Set up authentication
   * Create a new project
   * Create and save a new flow
   * Create and run a job for the flow

.. code-block:: python

   from ibm_watsonx_data_integration.common.auth import IAMAuthenticator
   from ibm_watsonx_data_integration import Platform
   from ibm_watsonx_data_integration.services.datastage import *

   # 1. Set up authentication
   api_key = 'API_KEY'  #pragma: allowlist secret
   auth = IAMAuthenticator(api_key=api_key)
   platform = Platform(auth, base_api_url='https://api.ca-tor.dai.cloud.ibm.com')

   # 2. Create a new project
   project = platform.create_project(
      name='My first project',
      description='Building sample batch flows',
      tags=['flow_test_project'],
      public=True,
      project_type='wx'
   )
   project

   # 3. Create and save a new flow
   # Flow
   flow = project.create_flow(
      name='RowGenPeek',
      environment=None,
      flow_type='batch'
   )
   # Stages
   row_generator = flow.add_stage('Row Generator', 'Row_Generator')
   peek = flow.add_stage('Peek', 'Peek')
   # Links
   link_1 = row_generator.connect_output_to(peek)
   link_1.name = 'Link_1'
   row_generator_schema = link_1.create_schema()
   row_generator_schema.add_field('VARCHAR', 'COLUMN_1', length=100)

   project.update_flow(flow)

   # 4. Run a job for the flow
   row_gen_peek_job = project.create_job(name='RowGenPeek_job', flow=flow)
   job_start = row_gen_peek_job.start(name='RowGenPeek_job_run', description='')


.. _preparing_data__examples__hierarchical_data_flow:

Creating and Running a Hierarchical Data Flow with XML Parsing
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Here is an example of how to create and run a batch flow that uses the Hierarchical Data stage to parse an XML file using an XSD schema library.
The flow has no upstream source stage — the Hierarchical Data stage acts as the source via its XML Parser step — and writes the parsed records to a Sequential File stage.

.. note::
   Before running this example you need:

   * A schema library with an uploaded XSD file. See :ref:`XML Schema Libraries <preparing_data__schema_libraries>` for how to create one and upload a schema file.
   * The XML data file uploaded to your project's file storage and accessible by name (e.g. ``plant_collection.xml``).

This example covers four steps:
   * Set up authentication
   * Retrieve an existing project and schema library
   * Create and save the flow with an XML Parser assembly
   * Create and run a job for the flow

.. code-block:: python

   from ibm_watsonx_data_integration.common.auth import IAMAuthenticator
   from ibm_watsonx_data_integration import Platform
   from ibm_watsonx_data_integration.services.datastage import *
   from ibm_watsonx_data_integration.services.datastage.models.hierarchical.steps import XMLParserStep

   # 1. Set up authentication
   api_key = 'API_KEY'  # pragma: allowlist secret
   auth = IAMAuthenticator(api_key=api_key)
   platform = Platform(auth, base_api_url='https://api.ca-tor.dai.cloud.ibm.com')

   # 2. Retrieve an existing project
   project = platform.projects.get(name='My first project')


   # 3. Create and save the flow
   flow = project.create_flow(
      name='XMLParserFlow',
      environment=None,
      flow_type='batch'
   )

   # Hierarchical Data acts as the source — no upstream stage needed
   hierarchical_data = flow.add_stage('Hierarchical Data', 'Hierarchical_Data')
   seq_file = flow.add_stage('Sequential File', 'Sequential_File')
   seq_file.configuration.file = ['output.csv']
   seq_file.configuration.data_asset_name = 'output.csv'
   seq_file.configuration.create_data_asset = True
   seq_file.configuration.file_update_mode = 'overwrite'

   link_out = hierarchical_data.connect_output_to(seq_file)
   link_out.name = 'Link_out'

   # Assembly configuration
   assembly = hierarchical_data.assembly

   xml_parser = assembly.add_step('XMLParser', 'XML_Parser')
   xml_parser.configuration.xml_source = 'singleFile'
   xml_parser.configuration.xml_file = 'plant_collection.xml'
   xml_parser.configuration.set_validation_preset('minimal')

   # Retrieve and add schema library
   hierarchical_data.add_schema_library(plant_lib)
   plant_lib = project.schema_libraries.get(name='PlantCollection')
   # Bind the XSD schema from the library — sets the document root and schema data
   xml_parser.configuration.set_doc_root_from_library(plant_lib, 'plant_collection')

   assembly.input_step.disconnect_output_from(assembly.output_step)
   link_in = assembly.input_step.connect_output_to(xml_parser)
   link_in.name = 'Link_in'
   link_parsed = xml_parser.connect_output_to(assembly.output_step)
   link_parsed.name = 'Link_parsed'

   # Propagate leaf fields from the parser schema to the output step.
   assembly.output_step.propagate(xml_parser)

   project.update_flow(flow)

   # 4. Run a job for the flow
   job = project.create_job(name='XMLParserFlow_job', flow=flow)
   job_start = job.start(name='XMLParserFlow_job_run', description='')


.. _preparing_data__examples__streaming_flow:

.. note::
   **Important for all streaming flow examples:** Before any streaming flow can be run, you must retrieve the installation command for the engine of the environment by calling the :py:meth:`Environment.get_installation_command() <ibm_watsonx_data_integration.services.streamsets.models.environment_model.Environment.get_installation_command>` method.
   Then, replace the ``SSET_API_KEY`` variable in the command with your ``api_key`` and run the command.

   .. code-block:: python

      # Replace the returned command's SSET_API_KEY with your api_key, then run the command.
      environment.get_installation_command()

Creating and Running a Streaming Flow
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Here is an example of how to create and run a simple streaming flow. The flow contains a Dev Raw Data Source connected to a Trash stage. The following image shows what the flow looks like in the UI.

.. image:: /_static/images/flows/devtrash.png
   :alt: Screenshot of the Dev Raw Data Source Trash flow.
   :align: center
   :width: 100%


This example covers six steps:
   * Set up authentication
   * Create a new project
   * Create a new environment
   * Create and save a new flow
   * Create and run a job for the flow
   * Retrieve and run the engine installation command

.. code-block:: python

   from ibm_watsonx_data_integration.common.auth import IAMAuthenticator
   from ibm_watsonx_data_integration import Platform
   from ibm_watsonx_data_integration.services.datastage import *

   # 1. Set up authentication
   api_key = 'API_KEY'  # pragma: allowlist secret
   auth = IAMAuthenticator(api_key=api_key)
   platform = Platform(auth, base_api_url='https://api.ca-tor.dai.cloud.ibm.com')

   # 2. Create a new project
   project = platform.create_project(
      name='My first project',
      description='Building sample streaming flows',
      tags=['flow_test_project'],
      public=True,
      project_type='wx'
   )

   # 3. Create a new environment
   environment = project.create_environment(
        name='My first environment',
        engine_version=platform.available_engine_versions[0],
    )

   # 4. Create and save a new flow
   # Flow
   flow = project.create_flow(
      name='DevRawDataSourceTrash',
      environment=environment,
      flow_type='streaming'
   )
   # Stages
   dev = flow.add_stage('Dev Raw Data Source')
   trash = flow.add_stage('Trash')

   # Links
   dev.connect_output_to(trash)

   project.update_flow(flow)

   # 5. Run a job for the flow
   dev_trash_job = project.create_job(name='DevRawDataSourceTrash_job', flow=flow)
   job_start = dev_trash_job.start(name='DevRawDataSourceTrash_job_run', description='')

.. _preparing_data__examples__streaming_flow_with_parameter_sets:

Creating a Streaming Flow with Parameter Sets
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Here is an example of how to create a streaming flow that uses parameter sets to make the flow more flexible and reusable. The flow contains a Dev Raw Data Source connected to a Delay stage, which is then connected to a Trash stage. The Dev Raw Data Source stage is configured using multiple parameters from a parameter set.

.. note::
   Parameter sets make your flows more flexible by allowing you to change configuration values without modifying the flow itself.
   For more information about parameter sets, see :ref:`Parameter Sets <preparing_data__parameter_sets>`.

This example covers seven steps:
   * Set up authentication
   * Retrieve an existing project
   * Create a parameter set with multiple parameters
   * Create a new environment
   * Create and save a new flow with a parameter set
   * Configure stages using multiple parameters
   * Create and run a job for the flow

.. skip: start 'Running the whole example streaming job can take a long time'

.. code-block:: python

   from ibm_watsonx_data_integration.common.auth import IAMAuthenticator
   from ibm_watsonx_data_integration import Platform
   from ibm_watsonx_data_integration.cpd_models.parameter_set_model import ParameterType

   # 1. Set up authentication
   api_key = 'API_KEY'  # pragma: allowlist secret
   auth = IAMAuthenticator(api_key=api_key)
   platform = Platform(auth, base_api_url='https://api.ca-tor.dai.cloud.ibm.com')

   # 2. Retrieve an existing project
   project = platform.projects.get(name='My first project')

   # 3. Create a parameter set with multiple parameters
   paramset = project.create_parameter_set('streaming_config')
   paramset.add_parameter(parameter_type=ParameterType.String, name='data_format', value='JSON')
   paramset.add_parameter(parameter_type=ParameterType.String, name='number_of_threads', value='1')
   paramset.add_parameter(parameter_type=ParameterType.String, name='stop_after_first_batch', value='false')
   project.update_parameter_set(paramset)

   # 4. Create a new environment
   environment = project.create_environment(
       name='My parameter set environment',
       engine_version=platform.available_engine_versions[0],
   )

   # 5. Create and save a new flow with parameter set
   flow = project.create_flow(
       name='DevDelayTrash',
       environment=environment,
       flow_type='streaming'
   )
   dev = flow.add_stage('Dev Raw Data Source')
   delay = flow.add_stage('Delay')
   trash = flow.add_stage('Trash')
   dev.connect_output_to(delay)
   delay.connect_output_to(trash)

   # 6. Configure stages using multiple parameters
   flow.use_parameter_set(paramset)
   dev.data_format = '${streaming_config__data_format}'
   dev.number_of_threads = '${streaming_config__number_of_threads}'
   dev.stop_after_first_batch = '${streaming_config__stop_after_first_batch}'
   project.update_flow(flow)

   # 7. Create and run a job for the flow
   dev_delay_job = project.create_job(name='DevDelayTrash_job', flow=flow)
   job_start = dev_delay_job.start(name='DevDelayTrash_job_run', description='')

   # Override parameters at job run level (applies only to this specific run)
   job_start_custom = dev_delay_job.start(
       name='DevDelayTrash_job_run_custom',
       description='',
       runtime_parameters={
           'streaming_config.data_format': 'TEXT',
           'streaming_config.number_of_threads': '2',
           'streaming_config.stop_after_first_batch': 'true'
       }
   )

.. skip: end


.. _preparing_data__examples__udi:

Creating and Running a UDI Flow
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Here is an example of how to create and run a UDI (Unstructured Data Integration) flow. The flow ingests
document assets from a project, extracts their content, chunks the text, detects and redacts PII/HAP, and
generates embeddings.


.. image:: /_static/images/flows/example_flow.png
   :alt: Screenshot of the example UDI flow.
   :align: center
   :width: 100%


This example covers five steps:
   * Set up authentication
   * Retrieve an existing project
   * Get document assets from the project
   * Create and save a new UDI flow
   * Add operators to the flow

.. code-block:: python

    api_key = 'API_KEY'  # pragma: allowlist secret
    auth = IAMAuthenticator(api_key=api_key)
    platform = Platform(auth, base_api_url='https://api.ca-tor.dai.cloud.ibm.com')

    # 2. Retrieve an existing project
    project = platform.projects.get(project_id='PROJECT_ID')

    document_assets = [asset for asset in project.assets if asset.name.lower().endswith('.pdf')]
    asset_ids = [asset.asset_id for asset in document_assets[:2]]

    # 4. Create and save a new UDI flow
    udi_flow = project.create_flow(
        name='UDI Flow Example',
        description='Example UDI flow with entity extraction',
        flow_type='udi'
    )

    # 5. Add operators to the flow
    ingest_op = udi_flow.add_operator(
        operator_type=OperatorType.INGEST_CPD_ASSETS,
        name='ingest_documents',
        max_file_size=100,
        max_files=200,
        data_assets=asset_ids
    )

    extract_op = udi_flow.add_operator(
        operator_type=OperatorType.EXTRACT_CPD,
        name='extract_content',
        ocr_mode='disabled',
        extract_entity=False,
        extract_schema=False,
        custom_schema={},
        document_classes=[],
        generic_kvp=False,
        create_embedded_images='enabled_text',
        languages=None
    )

    chunker_op = udi_flow.add_operator(
        operator_type=OperatorType.CHUNKER,
        name='chunk_documents',
        chunk_type='watsonx',
        chunk_size=4000,
        chunk_overlap=800
    )

    project.update_flow(udi_flow)


.. _preparing_data__examples__entity_extraction:

Entity Extraction
~~~~~~~~~~~~~~~~~~

Here is an example of how to extract entities from documents in a UDI flow. Entity extraction relies on one
or more **document classes**, which define the types of entities to detect. Document classes are uploaded to
the project, and then referenced directly in the Extract operator's ``document_classes`` parameter, alongside
``extract_entity=True``.

This example covers four steps:
   * Set up authentication
   * Retrieve an existing project and flow
   * Upload a document class
   * Configure the Extract operator for entity extraction

.. code-block:: python

    from ibm_watsonx_data_integration.common.auth import IAMAuthenticator
    from ibm_watsonx_data_integration import Platform
    from ibm_watsonx_data_integration.services.udi.models import OperatorType

    api_key = 'API_KEY'  # pragma: allowlist secret
    BASE_API_URL = 'https://api.ca-tor.dai.cloud.ibm.com'
    PROJECT_ID = 'PROJECT_ID'
    WML_BASE_URL = 'https://us-south.ml.cloud.ibm.com'

    auth = IAMAuthenticator(api_key=api_key)
    platform = Platform(auth=auth, base_api_url=BASE_API_URL, wml_base_url=WML_BASE_URL)  # pragma: allowlist secret
    # 2. Retrieve an existing project
    project = platform.projects.get(project_id=PROJECT_ID)

    # 3. Configure the Extract operator for entity extraction
    # extract_entity=True turns on entity extraction, and document_classes
    # tells the operator which uploaded document class(es) to extract against.
    extract_op = udi_flow.get_operator(name='extract_content')
    extract_op.extract_entity = True
    extract_op.document_classes = [document_class]

    project.update_flow(udi_flow)

    # 4. Run a job for the flow
    entity_extraction_job = project.create_job(name='EntityExtraction_job', flow=udi_flow)
    job_start = entity_extraction_job.start(name='EntityExtraction_job_run', description='')

.. note::
   You can also add document class details directly when adding the
   Extract operator, by setting ``extract_entity=True`` and populating ``document_classes`` at
   creation time. Document class fetching and updating will be added in the next version:

   .. code-block:: python

      extract_op = udi_flow.add_operator(
         operator_type=OperatorType.EXTRACT_CPD,
         name='extract_content',
         ocr_mode='disabled',
         extract_entity=True,
         extract_schema=False,
         custom_schema={},
         document_classes=[],
         generic_kvp=False,
         create_embedded_images='enabled_text',
         languages=None
      )


.. _preparing_data__examples__udi_extract_entity:

Branching and Merging
~~~~~~~~~~~~~~~~~~~~~~

Here is an example of how to create a UDI flow with branching and merging operators. The flow splits
processing into multiple conditional branches based on document quality, applies different operators to
each branch, and then merges the branches back into a single flow before continuing.


.. image:: /_static/images/flows/branching_merging.png
   :alt: Screenshot of the branching and merging flow.
   :align: center
   :width: 100%



This example covers seven steps:
   * Set up authentication
   * Retrieve an existing project and document assets
   * Create a new UDI flow
   * Add initial operators (before branching)
   * Add a branching operator with multiple branches
   * Add a merge operator to combine the branches
   * Save and run the flow

.. code-block:: python

    from ibm_watsonx_data_integration.common.auth import IAMAuthenticator
    from ibm_watsonx_data_integration import Platform
    from ibm_watsonx_data_integration.services.udi.models import OperatorType

    # 1. Set up authentication
    api_key = 'API_KEY'  # pragma: allowlist secret
    BASE_API_URL = 'https://api.ca-tor.dai.cloud.ibm.com'
    PROJECT_ID = 'PROJECT_ID'
    WML_BASE_URL = 'https://us-south.ml.cloud.ibm.com'

    auth = IAMAuthenticator(api_key=api_key)
    platform = Platform(auth=auth, base_api_url=BASE_API_URL, wml_base_url=WML_BASE_URL)  # pragma: allowlist secret
    # 2. Retrieve an existing project
    project = platform.projects.get(project_id=PROJECT_ID)

    document_assets = [asset for asset in project.assets if asset.name.lower().endswith('.pdf')]
    asset_ids = [asset.asset_id for asset in document_assets[:2]]

    # 3. Create a new UDI flow
    udi_flow = project.create_flow(
        name='UDI Branching Merge Example',
        description='UDI flow demonstrating branching and merging',
        flow_type='udi'
    )

    # 4. Add initial operators (before branching)
    ingest_op = udi_flow.add_operator(
        operator_type=OperatorType.INGEST_CPD_ASSETS,
        name='Ingest Assets',
        data_assets=asset_ids
    )
    extract_op = udi_flow.add_operator(
        operator_type=OperatorType.EXTRACT_CPD,
        name='Extract Data from PDF'
    )
    doc_quality_op = udi_flow.add_operator(
        operator_type=OperatorType.DOC_QUALITY,
        name='Document Quality Check'
    )

    # 5. Add a branching operator with multiple branches
    quality_branch = udi_flow.add_operator(
        operator_type=OperatorType.BRANCHING,
        name='Quality-Based Processing Branch'
    )

    high_quality = quality_branch.add_branch(
        condition='docq_total_words >= 100',
        label='High Quality',
        merge_link_name='high_quality_link'
    )
    high_quality.add_operator(
        operator_type=OperatorType.CHUNKER,
        name='High Quality Chunker',
        chunk_size=1000,
        chunk_overlap=200,
        chunk_type='watsonx'
    )
    high_quality.add_operator(
        operator_type=OperatorType.EMBEDDINGS,
        name='High Quality Embeddings'
    )

    low_quality = quality_branch.add_branch(
        condition='docq_total_words < 100',
        label='Low Quality',
        merge_link_name='low_quality_link'
    )
    low_quality.add_operator(
        operator_type=OperatorType.DOC_QUALITY,
        name='Re-check Quality'
    )
    low_quality.add_operator(
        operator_type=OperatorType.CHUNKER,
        name='Low Quality Chunker',
        chunk_size=500,
        chunk_overlap=100
    )
    low_quality.add_operator(
        operator_type=OperatorType.EMBEDDINGS,
        name='Low Quality Embeddings'
    )

    # 6. Add a merge operator to combine the branches
    merge_op = udi_flow.add_operator(
        operator_type=OperatorType.MERGE,
        name='Merge Quality Branches',
        merge_type='rows'  # Options: 'rows' or 'columns'
    )

    project.update_flow(udi_flow)

    # 7. Create and run a job for the flow
    branching_job = project.create_job(name='BranchingMerge_job', flow=udi_flow)
    job_start = branching_job.start(name='BranchingMerge_job_run', description='')

.. note::
   Each branch created with ``add_branch()`` requires a unique ``merge_link_name``, which the Merge operator
   uses to identify and recombine data from each branch. Branches can also contain nested branching
   operators.
