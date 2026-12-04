.. _mcp_server__tools:

MCP Server Tools
================

The ``ibm_watsonx_data_integration_mcp`` server provides several tools that enable AI assistants to interact with IBM watsonx.data integration workflows. These tools are automatically used by your AI assistant when needed - you don't need to call them manually.

Tools Overview
--------------

Documentation Tools
~~~~~~~~~~~~~~~~~~~

- **search_sdk_documentation** - Search SDK documentation using semantic similarity
- **get_model_reference** - Look up exact model definitions, field lists, and enum values

Version Tools
~~~~~~~~~~~~~

- **get_version** - Get the version of the MCP server or of the IBM watsonx.data Integration SDK

Resource Tools
~~~~~~~~~~~~~~

- **list_resources** - List all available MCP resources
- **read_resource** - Read a specific resource by URI

Execution Tools
~~~~~~~~~~~~~~~

- **execute_script** - Execute generated Python scripts, keeping variables between runs in the same session (requires auth)
- **get_execution_result** - Get the result of a long-running script (requires auth)
- **cancel_execution** - Stop a running script (requires auth)

Session Tools
~~~~~~~~~~~~~

- **manage_session** - List, inspect, or clear the variables saved for script sessions

Stage Discovery Tools (Streaming)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- **list_available_streaming_stages** - List available streaming stages (requires auth)
- **list_all_available_stage_configurations_streaming** - Get streaming stage configurations (requires auth)

Stage Discovery Tools (Batch)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- **list_available_batch_stages** - List available batch stages (requires auth)
- **list_all_available_stage_configurations_batch** - Get batch stage configurations (requires auth)

Operator Discovery Tools (UDI)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- **list_available_udi_operators** - List available UDI operators (requires auth)
- **list_all_available_operator_configurations_udi** - Get UDI operator configurations (requires auth)

Available Tools
---------------

search_sdk_documentation
~~~~~~~~~~~~~~~~~~~~~~~~

Searches IBM watsonx.data Integration SDK documentation using semantic similarity. This tool uses vector search to find the most relevant documentation sections across all indexed SDK documentation based on a natural language query. The server indexes the documentation that matches the installed SDK version (see :ref:`mcp_docs_version_matching`).

**Parameters**:

- ``query`` (required): Search query describing what to find
- ``top_k`` (optional): Number of top results to return (default: 5, max: 20)

**Returns**: Relevant documentation sections with source information. If no documentation could be loaded when the server started, returns an error message instead.

**Example queries**:

- "How do I authenticate with the platform?"
- "Creating a batch flow with PostgreSQL"
- "Streaming flow configuration options"
- "Job execution and monitoring"

get_model_reference
~~~~~~~~~~~~~~~~~~~

Returns the authoritative field list, enum/Literal values, and method signatures for a named SDK model class. Provides complete field definitions with types and defaults, and strips Pydantic boilerplate methods for clarity. If the class name is not found, provides fuzzy suggestions based on edit distance.

**Parameters**:

- ``class_name`` (required): The exact class name (case-sensitive), e.g. 'ProjectCollaborator', 'JobRun', 'BatchFlow', 'FlowValidationError'

**Returns**: Plain-text reference entry with fields, types, properties, and methods. If class not found, returns error message with suggested similar class names.

**Example class names**:

- ``ProjectCollaborator``
- ``JobRun``
- ``FlowValidationError``
- ``Schedule``

get_version
~~~~~~~~~~~

Returns the version of the MCP server or of the installed IBM watsonx.data Integration SDK.

**Parameters**:

- ``component`` (required): ``mcp`` for the MCP server version, or ``sdk`` for the SDK version

**Returns**: Version string

list_resources
~~~~~~~~~~~~~~

Lists all available MCP resources including best practices, intent templates, and skills. Resources are exposed as tools via the ResourcesAsTools transform.

**Returns**: List of available resources with their URIs

read_resource
~~~~~~~~~~~~~

Reads a specific resource by URI. Resources include best practices documentation, intent document templates, and skill guides.

**Parameters**:

- ``uri`` (required): The URI of the resource to read

**Example URIs**:

- ``watsonx://best_practices``
- ``intent://overview``
- ``intent://batch-flow``
- ``intent://streaming-flow``
- ``intent://udi-flow``
- ``skill://platform/SKILL.md``
- ``skill://project/SKILL.md``
- ``skill://batch-flows/SKILL.md``
- ``skill://streaming-flows/SKILL.md``
- ``skill://create-udi-flow/SKILL.md``
- ``skill://jobs-and-job-runs/SKILL.md``

execute_script
~~~~~~~~~~~~~~

Executes a generated Python script in an isolated subprocess. Variables a script creates are saved to its session, so later scripts in the same session can reuse objects such as ``auth``, ``platform``, ``project``, and ``flow`` without recreating them. Imported modules, functions, names that start with an underscore, and objects that can't be pickled are not saved, so each script must repeat the imports it uses. The script runs with telemetry headers identifying MCP server usage.

**Parameters**:

- ``code`` (required): The Python script to execute
- ``session_id`` (optional): The session to run the script in. If omitted, the server starts a new session and returns its ID. Pass that ID on later calls to reuse the saved variables.
- ``disable_cache`` (optional): If ``true``, the script doesn't load or save session variables (default: ``false``). Intended for troubleshooting.

**Returns**: A JSON object whose ``status`` field is one of:

- ``completed`` - The script exited successfully, and its variables were saved to the session.
- ``failed`` - The script exited with a non-zero return code, for example because of an unhandled exception. ``error`` describes the failure, and the script's traceback appears in ``output``.
- ``timeout`` - The script ran longer than the subprocess timeout (default: 600 seconds). Its variables were not saved.
- ``cancelled`` - The script was stopped with ``cancel_execution``.
- ``interrupted`` - The server restarted while the script was running. Run the script again.
- ``running`` - The script was still running when the poll budget (default: 50 seconds) ran out, or the session was already running another script. Call ``get_execution_result`` with the returned ``execution_id``.
- ``rejected`` - The server was already running its maximum number of scripts (default: 16). Try again later.

A finished result also includes ``execution_id``, ``session_id``, ``output``, and the output paging fields described under ``get_execution_result``.

**Availability**: Both stdio and SSE transports (can be disabled with ``--disable-execution-tools``)

**Security**: Rejects scripts that access private attributes (patterns matching ``\._[a-zA-Z]``)

To change the timeout, the poll budget, or other limits, see :ref:`mcp_execution_settings`.

get_execution_result
~~~~~~~~~~~~~~~~~~~~

Returns the result of a script that ``execute_script`` reported as ``running``. This tool is read-only and safe to call repeatedly. It never runs code.

**Parameters**:

- ``execution_id`` (required): The ``execution_id`` returned by ``execute_script``
- ``wait_seconds`` (optional): How long to wait for the script to finish before returning (default: 50). The wait never exceeds the server's poll budget.
- ``output_offset`` (optional): Byte offset to start reading output from (default: 0)
- ``max_output_bytes`` (optional): Maximum number of output bytes to return (default: 65536)
- ``tail`` (optional): If ``true``, return the last ``max_output_bytes`` of output instead of reading from ``output_offset`` (default: ``false``)

**Returns**: A JSON object with the same ``status`` values as ``execute_script``. While the script is running, the object includes ``elapsed_seconds``. After the script finishes, the object includes:

- ``output`` - Captured output (stdout and stderr) for the requested range
- ``output_offset`` and ``next_offset`` - Where this page of output starts, and where the next page starts
- ``total_output_bytes`` - Total size of the captured output
- ``output_truncated`` - ``true`` if more output is available. Call again with ``output_offset`` set to ``next_offset``.
- ``capture_capped`` - ``true`` if the script produced more output than the server keeps (default: 100 MiB)
- ``error`` - Why the script failed or timed out, when applicable
- ``traceback`` and ``detail`` - Extra diagnostics, when available. For example, ``detail`` explains an ``interrupted`` status.

If the ``execution_id`` is unknown or its result has been removed, ``status`` is ``unknown``. Finished results are kept for at least 5 minutes after they're first returned, or 24 hours if they're never retrieved, unless the server reaches its record limit.

**Availability**: Both stdio and SSE transports (can be disabled with ``--disable-execution-tools``)

cancel_execution
~~~~~~~~~~~~~~~~

Stops a running script and marks it ``cancelled``. The session can run another script right away, and output captured before the cancellation is kept. Cancelling a script that has already finished does nothing and returns its current result.

**Parameters**:

- ``execution_id`` (required): The ``execution_id`` returned by ``execute_script``

**Returns**: The result object for the execution, or ``status`` ``unknown`` if the ``execution_id`` is not found

**Availability**: Both stdio and SSE transports (can be disabled with ``--disable-execution-tools``)

manage_session
~~~~~~~~~~~~~~

Lists, inspects, or clears the variables saved for ``execute_script`` sessions.

**Parameters**:

- ``action`` (required): The action to perform:

  - ``list`` - List the IDs of all sessions that have saved variables
  - ``inspect`` - List the names and types of the variables saved for a session
  - ``clear`` - Delete a session's saved variables and stored script results. The next script in that session starts fresh.

- ``session_id`` (required for ``inspect`` and ``clear``): The session to act on

**Returns**: A text summary of the result

**Availability**: Both stdio and SSE transports. ``--disable-execution-tools`` does not disable this tool.

list_available_streaming_stages
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Returns all available stage information for a streaming flow, including stage type (origin, processor, destination, executor) and library name. This requires an engine to be installed in the environment.

**Parameters**:

- ``project_id`` (required): Project ID
- ``flow_id`` (required): Flow ID
- ``base_api_url`` (optional): The API URL (uses region_name if not provided)
- ``base_url`` (optional): The base authentication URL (default: ``https://cloud.ibm.com``)
- ``region_name`` (optional, SaaS only): Region name from IBMCloudRegion enum (e.g., 'TORONTO', 'DALLAS', 'FRANKFURT', 'LONDON', 'TOKYO', 'SYDNEY'). Required when ``base_api_url`` is not provided; there is no default region.

**Returns**: List of stage information dictionaries with complete stage metadata (excludes config_definitions)

**Availability**: Both stdio and SSE transports (can be disabled with ``--disable-execution-tools``)

list_all_available_stage_configurations_streaming
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Returns comprehensive configuration information for specified streaming stage types, including all available properties, their types, default values, accepted values, and whether fields are required or optional.

**Parameters**:

- ``project_id`` (required): Project ID
- ``flow_id`` (required): Flow ID
- ``stage_labels`` (required): List of specific stage labels to get configurations for
- ``base_api_url`` (optional): The API URL (uses region_name if not provided)
- ``base_url`` (optional): The base authentication URL (default: ``https://cloud.ibm.com``)
- ``region_name`` (optional, SaaS only): Region name from IBMCloudRegion enum (e.g., 'TORONTO', 'DALLAS', 'FRANKFURT', 'LONDON', 'TOKYO', 'SYDNEY'). Required when ``base_api_url`` is not provided; there is no default region.
- ``page`` (optional): 1-based page number (default: 1)
- ``page_size`` (optional): Number of stage labels per page (default: 5, min: 1, max: 10)

**Returns**: A paginated object:

- ``page``, ``page_size``, ``total_items``, and ``total_pages`` - Pagination details. If ``total_pages`` is greater than 1, call the tool again with the next ``page`` value.
- ``data`` - Dictionary mapping stage labels to lists of configuration properties. Each property includes:

  - ``description``: Configuration field description
  - ``sdk_config_name``: The actual key used in Stage.configuration
  - ``type``: Field type
  - ``required``: Whether the field is required
  - ``default``: Default value
  - ``accepted_values``: List of accepted values (if applicable)

If the flow's available stages can't be read, the tool returns an object with only an ``error`` field.

**Availability**: Both stdio and SSE transports (can be disabled with ``--disable-execution-tools``)

list_available_batch_stages
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Returns all available stage information for a batch flow. Retrieves available stages from a batch flow's available_stages property and returns complete stage metadata.

**Parameters**:

- ``project_id`` (required): Project ID
- ``flow_id`` (required): Batch flow ID
- ``base_api_url`` (optional): The API URL (uses region_name if not provided)
- ``base_url`` (optional): The base authentication URL (default: ``https://cloud.ibm.com``)
- ``region_name`` (optional, SaaS only): Region name from IBMCloudRegion enum (e.g., 'TORONTO', 'DALLAS', 'FRANKFURT', 'LONDON', 'TOKYO', 'SYDNEY'). Required when ``base_api_url`` is not provided; there is no default region.

**Returns**: List of stage information dictionaries with complete stage metadata

**Availability**: Both stdio and SSE transports (can be disabled with ``--disable-execution-tools``)

list_all_available_stage_configurations_batch
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Returns comprehensive configuration information for specified batch stage types, including all available properties, their types, default values, and enum information. Uses runtime introspection of stage configuration classes to provide accurate, up-to-date information.

**Parameters**:

- ``stage_labels`` (required): List of specific stage labels to get configurations for (e.g., ["Row Generator", "PostgreSQL"])
- ``page`` (optional): 1-based page number (default: 1)
- ``page_size`` (optional): Number of stage labels per page (default: 5, min: 1, max: 10)

**Returns**: A paginated object:

- ``page``, ``page_size``, ``total_items``, and ``total_pages`` - Pagination details. If ``total_pages`` is greater than 1, call the tool again with the next ``page`` value.
- ``data`` - Dictionary mapping stage labels to their configuration details, including:

  - ``configuration_class``: Name of the configuration class
  - ``available_properties``: Dictionary of properties with:

    - ``type``: Type annotation string
    - ``default_value``: Default value as a string (enum defaults are shown as ``<enum_class>.<MEMBER>``)
    - ``value_type``: Python type name
    - ``description``: Field description (if available from Pydantic model)
    - ``enum_values``: Dictionary of enum member names to values (if applicable)
    - ``enum_class``: Enum class name, prefixed with its module name (if applicable)
    - ``enum_import``: Import path for the enum (if applicable)
    - ``model_class``: Class name of the nested model, for properties that take a nested model
    - ``model_import``: Import path for the nested model (if applicable)
    - ``model_fields``: Dictionary of the nested model's field names to their types (if applicable)

A stage label that can't be resolved appears in ``data`` with an ``error`` entry. If the lookup fails entirely, the tool returns an object with only an ``error`` field.

**Availability**: Both stdio and SSE transports (can be disabled with ``--disable-execution-tools``)

list_available_udi_operators
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Returns all available operator information for a UDI (Unstructured Data Integration) flow, read from the flow's ``operators_metadata`` property.

**Parameters**:

- ``project_id`` (required): Project ID
- ``flow_id`` (required): UDI flow ID
- ``base_api_url`` (optional): The API URL (uses region_name if not provided)
- ``base_url`` (optional): The base authentication URL (default: ``https://cloud.ibm.com``)
- ``region_name`` (optional, SaaS only): Region name from IBMCloudRegion enum (e.g., 'TORONTO', 'DALLAS', 'FRANKFURT', 'LONDON', 'TOKYO', 'SYDNEY'). Required when ``base_api_url`` is not provided; there is no default region.

**Returns**: List of operator information dictionaries with complete operator metadata

**Availability**: Both stdio and SSE transports (can be disabled with ``--disable-execution-tools``)

list_all_available_operator_configurations_udi
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Returns the configurable properties for the specified UDI operator types, including their types, default values, and accepted values.

**Parameters**:

- ``project_id`` (required): Project ID
- ``flow_id`` (required): UDI flow ID
- ``operator_types`` (required): List of operator types to get configurations for. Use the exact ``operator_type`` values returned by ``list_available_udi_operators``.
- ``base_api_url`` (optional): The API URL (uses region_name if not provided)
- ``base_url`` (optional): The base authentication URL (default: ``https://cloud.ibm.com``)
- ``region_name`` (optional, SaaS only): Region name from IBMCloudRegion enum (e.g., 'TORONTO', 'DALLAS', 'FRANKFURT', 'LONDON', 'TOKYO', 'SYDNEY'). Required when ``base_api_url`` is not provided; there is no default region.
- ``page`` (optional): 1-based page number (default: 1)
- ``page_size`` (optional): Number of operator types per page (default: 5, min: 1, max: 10)

**Returns**: A paginated object:

- ``page``, ``page_size``, ``total_items``, and ``total_pages`` - Pagination details. If ``total_pages`` is greater than 1, call the tool again with the next ``page`` value.
- ``data`` - Dictionary mapping operator types to lists of configuration properties. Each property includes:

  - ``name``: Property name
  - ``description``: Property description
  - ``sdk_config_name``: The key used in the operator's configuration
  - ``type``: Property type
  - ``required``: Whether the property is required
  - ``default``: Default value
  - ``accepted_values``: List of accepted values (if applicable)
  - ``min_value`` and ``max_value``: Numeric bounds (if defined)

If the flow's operators can't be read, the tool returns an object with only an ``error`` field.

**Availability**: Both stdio and SSE transports (can be disabled with ``--disable-execution-tools``)

Discovery Result Caching
~~~~~~~~~~~~~~~~~~~~~~~~

The stage and operator discovery tools cache their results in memory for as long as the server runs. Repeated calls with the same arguments are answered from the cache, and requesting another page of configuration results doesn't fetch them again. Restart the server to see stages or operators that became available after the first call. To change the number of cached results per tool, or to turn caching off, set ``DATA_INTG_MCP_STAGE_CACHE_SIZE`` (see :ref:`mcp_execution_settings`).

.. include:: _tool_availability.rst

See :ref:`mcp_server__mcp_server_setup` for more information on configuration and security.
