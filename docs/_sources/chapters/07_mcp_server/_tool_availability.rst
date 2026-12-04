Tool Availability
-----------------

All tools are available in both stdio and SSE transport modes. Tools that run scripts or connect to your watsonx.data integration instance are registered only when execution tools are enabled, which is the default. Use the ``--disable-execution-tools`` flag to turn them off:

.. list-table::
   :header-rows: 1
   :widths: 40 15 45

   * - Tool
     - Requires Auth
     - Can Be Disabled
   * - ``search_sdk_documentation``
     - No
     - No
   * - ``get_model_reference``
     - No
     - No
   * - ``get_version``
     - No
     - No
   * - ``list_resources``
     - No
     - No
   * - ``read_resource``
     - No
     - No
   * - ``manage_session``
     - No
     - No
   * - ``execute_script``
     - Yes
     - Yes (via ``--disable-execution-tools``)
   * - ``get_execution_result``
     - Yes
     - Yes (via ``--disable-execution-tools``)
   * - ``cancel_execution``
     - Yes
     - Yes (via ``--disable-execution-tools``)
   * - ``list_available_streaming_stages``
     - Yes
     - Yes (via ``--disable-execution-tools``)
   * - ``list_all_available_stage_configurations_streaming``
     - Yes
     - Yes (via ``--disable-execution-tools``)
   * - ``list_available_batch_stages``
     - Yes
     - Yes (via ``--disable-execution-tools``)
   * - ``list_all_available_stage_configurations_batch``
     - Yes
     - Yes (via ``--disable-execution-tools``)
   * - ``list_available_udi_operators``
     - Yes
     - Yes (via ``--disable-execution-tools``)
   * - ``list_all_available_operator_configurations_udi``
     - Yes
     - Yes (via ``--disable-execution-tools``)

**Notes:**

- Use ``--disable-execution-tools`` to disable script execution and the stage and operator discovery tools (recommended for remote/untrusted deployments)
- When execution tools are enabled, authentication is required
- When execution tools are disabled, authentication is optional
- Tools marked *Requires Auth* are registered only when execution tools are enabled, so the server needs credentials at startup to offer them
- ``manage_session`` is registered even when execution tools are disabled. Without ``execute_script``, no new sessions are created for it to manage.

.. Made with Bob
