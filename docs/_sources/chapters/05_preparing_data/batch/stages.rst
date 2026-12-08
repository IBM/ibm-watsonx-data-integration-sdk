.. invisible-code-block: python

    >>> row_gen = batch_flow.add_stage('Row Generator', 'Row_Generator_2')
    >>> peek = batch_flow.add_stage('Peek', 'Peek_2')

.. _preparing_data__batch_stages:

Stages
======

.. include:: ../shared/stages/introduction.rst

The SDK provides many ways to interact with a flow and its stages:
    * Adding a stage to a flow
    * Connecting stages
    * Editing a stage's configuration

.. _preparing_data__batch__listing_stages_in_flow:

Listing and Retrieving Stages in a Flow
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To list all the stages in a flow, you can use the :py:attr:`BatchFlow.stages <ibm_watsonx_data_integration.services.datastage.models.flow.batch_flow.BatchFlow.stages>` property. This returns a :py:class:`list` of :py:class:`~ibm_watsonx_data_integration.services.datastage.models.flow.dag.StageNode` instances.

.. code-block:: python

    >>> batch_flow.stages
    [RowGeneratorStage(label='Row_Generator'), PeekStage(label='Peek'), RowGeneratorStage(label='Row_Generator_2'), PeekStage(label='Peek_2')]

If you want to filter these stages using arguments, you can use the :py:meth:`Stages.get_all() <ibm_watsonx_data_integration.services.datastage.models.flow.batch_flow.BatchFlow.stages.get_all>` method.
These arguments can be any of the fields found in the configurations of the stages you want, such as the stage ``type`` or ``output_count``.

.. code-block:: python

    >>> batch_flow.stages.get_all(type="Row Generator")
    [RowGeneratorStage(label='Row_Generator'), RowGeneratorStage(label='Row_Generator_2')]

Finally, to retrieve a specific stage from a flow, use the :py:meth:`Stages.get() <ibm_watsonx_data_integration.services.datastage.models.flow.batch_flow.BatchFlow.stages.get>` method.
The ``label`` of a stage is a unique identifier, so you can pass this value to find the desired stage.

.. code-block:: python

    >>> batch_flow.stages.get(label="Row_Generator")
    RowGeneratorStage(label='Row_Generator')

.. _preparing_data__batch__add_stage_to_flow:

Adding a Stage to a Flow
~~~~~~~~~~~~~~~~~~~~~~~~

To add stages to a flow in the UI, open the dropdown menu on the left side of the flow edit page and select the stage you want to add.

.. image:: /_static/images/stages/add_batch_stage.png
   :alt: Screenshot for adding a stage.
   :align: center
   :width: 40%

In the SDK, you can use the :py:meth:`BatchFlow.add_stage() <ibm_watsonx_data_integration.services.datastage.models.flow.batch_flow.BatchFlow.add_stage>` method.
This method takes the stage's official ``type`` and its ``label``. The ``type`` is the unique identifier for that stage, and the ``label`` is the name you want to give it.

This method returns the newly created stage.

.. code-block:: python

    >>> amazon_rds = batch_flow.add_stage(type='Amazon RDS for PostgreSQL', label='Amazon RDS')
    >>> project.update_flow(batch_flow)
    <Response [201]>

You can find a list of all unique identifiers here: :py:meth:`BatchFlow.add_stage() <ibm_watsonx_data_integration.services.datastage.models.flow.batch_flow.BatchFlow.add_stage>`

**Alternative: Using BatchStageInfo**

You can also add stages using a :py:class:`~ibm_watsonx_data_integration.services.datastage.models.flow_stages.BatchStageInfo` object from the :py:attr:`BatchFlow.available_stages <ibm_watsonx_data_integration.services.datastage.models.flow.batch_flow.BatchFlow.available_stages>` property.
This approach is useful when you want to discover and add stages programmatically.

.. code-block:: python

    >>> # Get available stages
    >>> available_stages = batch_flow.available_stages
    >>>
    >>> # Find a specific stage by name
    >>> postgres_stage_info = available_stages.get(name='Amazon RDS for PostgreSQL')
    >>>
    >>> # Add the stage using stage_info
    >>> amazon_rds = batch_flow.add_stage(stage_info=postgres_stage_info, label='Amazon RDS')
    >>> project.update_flow(batch_flow)
    <Response [201]>

This approach provides better type safety and allows you to explore available stages before adding them to your flow.

.. _preparing_data__batch__remove_stage_from_flow:

Remove a Stage from a Flow
~~~~~~~~~~~~~~~~~~~~~~~~~~

In the UI, you can click the three dots at the top right of the stage and then click the delete button in the menu.

.. image:: /_static/images/stages/remove_batch_stage.png
   :alt: Screenshot for removing a stage.
   :align: center
   :width: 40%


In the SDK, you can remove a stage from a flow using the :py:meth:`BatchFlow.remove_stage() <ibm_watsonx_data_integration.services.datastage.models.flow.batch_flow.BatchFlow.remove_stage>` method,
and passing it an instance of :py:class:`~ibm_watsonx_data_integration.services.datastage.models.flow.dag.StageNode`.

All stages connected to this stage will be disconnected by this action.

This method does not return anything.

After removing stages, you need to call the :py:meth:`Project.update_flow() <ibm_watsonx_data_integration.cpd_models.project_model.Project.update_flow>` method to save the changes.

.. code-block:: python

    >>> amazon_sqs_consumer = batch_flow.stages.get(label="Amazon RDS")
    >>> batch_flow.remove_stage(amazon_sqs_consumer)
    >>> project.update_flow(batch_flow)
    <Response [201]>

.. _preparing_data__batch__listing_connected_links:

Listing all Links connected to a Stage
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In the SDK, you can list all links connected to a stage by using the :py:meth:`StageNode.get_input_links() <ibm_watsonx_data_integration.services.datastage.models.flow.dag.StageNode.get_input_links>` and :py:meth:`StageNode.get_output_links() <ibm_watsonx_data_integration.services.datastage.models.flow.dag.StageNode.get_output_links>` methods.
``batch_flow`` currently has a ``Row Generator`` stage connected to a ``Peek`` stage.

.. code-block:: python

    >>> Row_Generator_Stage = batch_flow.stages.get(label="Row_Generator")
    >>> Row_Generator_Stage.get_output_links()
    [Link_1 (src='Row_Generator', dest='Peek')]
    >>> Peek_Stage = batch_flow.stages.get(label="Peek")
    >>> Peek_Stage.get_input_links()
    [Link_1 (src='Row_Generator', dest='Peek')]


.. _preparing_data__batch__connecting_stages:

Connecting Stages
~~~~~~~~~~~~~~~~~

In the UI, to connect stages, you can click on the output of a stage and drag it to another stage.

.. image:: /_static/images/stages/connect_batch_stages.png
   :alt: Screenshot for connecting a stage.
   :align: center
   :width: 85%

In the SDK, you can connect batch stages by using the :py:meth:`Stage.connect_output_to() <ibm_watsonx_data_integration.services.datastage.models.flow.dag.StageNode.connect_output_to>` method.
This method connects two stages and returns the link created between them.

.. code-block:: python

    >>> row_gen = batch_flow.add_stage('Row Generator', 'Row_Generator') # a sample origin stage that generates data
    >>> peek = batch_flow.add_stage('Peek', 'Peek') # a sample destination stage that outputs all input to console
    >>> link = row_gen.connect_output_to(peek)


.. _preparing_data__batch__reference_and_reject_links:

Reference and Reject Links
~~~~~~~~~~~~~~~~~~~~~~~~~~

Every link is a primary link by default. A Lookup stage reads its lookup table from a reference link, and stages such as Lookup can send the rows they cannot process to a reject link.
In the SDK, mark a link with the :py:meth:`Link.reference() <ibm_watsonx_data_integration.services.datastage.models.flow.dag.Link.reference>` or :py:meth:`Link.reject() <ibm_watsonx_data_integration.services.datastage.models.flow.dag.Link.reject>` method.
Both methods change the link and return it.

A Lookup stage matches rows with its ``lookup_derivation`` property. Each entry names a reference link and lists the key derivations for it: ``key_expression`` is the primary-link column, ``key_column`` is the reference-link column, and ``key_type`` is ``'0'`` for an equality key.
Set ``lookup_failure`` to ``LOOKUP.LookupFail.reject`` to send unmatched primary rows to the reject link.

.. skip: start 'shows configuration only; covered by unit tests'

.. code-block:: python

    >>> from ibm_watsonx_data_integration.services.datastage.models.enums import LOOKUP
    >>> from ibm_watsonx_data_integration.services.datastage.models.stage_models.complex_stages.lookup import LookupDerivation
    >>> orders = batch_flow.add_stage('Row Generator', 'Orders')
    >>> customers = batch_flow.add_stage('Row Generator', 'Customers')
    >>> lookup = batch_flow.add_stage('Lookup', 'Lookup_Customer')
    >>> matched = batch_flow.add_stage('Peek', 'Peek_Matched')
    >>> unmatched = batch_flow.add_stage('Peek', 'Peek_Unmatched')
    >>> orders_link = orders.connect_output_to(lookup)
    >>> orders_link.name = 'Link_Orders'
    >>> customers_link = customers.connect_output_to(lookup).reference()
    >>> customers_link.name = 'Link_Customers'
    >>> matched_link = lookup.connect_output_to(matched)
    >>> unmatched_link = lookup.connect_output_to(unmatched).reject()
    >>> lookup.configuration.lookup_derivation = [
    ...     LookupDerivation(
    ...         reference_link='Link_Customers',
    ...         derivations=[{'key_expression': 'CUSTOMER_ID', 'key_type': '0', 'key_column': 'CUSTOMER_ID'}],
    ...         lookup_failure=LOOKUP.LookupFail.reject,
    ...     )
    ... ]

.. skip: end


.. _preparing_data__batch__input_link_ordering:

Ordering the Input Links of a Stage
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Some stages give each input link a role, such as the left and the right side of a Join.
By default, the SDK assigns the roles in the order in which you connect the links: the first link you connect gets the first role.
The order in which you add the stages does not matter.

.. list-table::
   :header-rows: 1

   * - Stage
     - Roles in their default order
   * - Join
     - ``Left``, then ``Intermediate 1``, ``Intermediate 2`` and so on, then ``Right``
   * - Lookup
     - ``Primary``, then ``Lookup 1``, ``Lookup 2`` and so on. The primary link always comes first, and the reference links keep the order in which you connected them.
   * - Merge
     - ``Main``, then ``Update 1``, ``Update 2`` and so on
   * - Change Capture
     - ``Before``, then ``After``
   * - Change Apply
     - ``Before``, then ``Change``

To choose the roles yourself, set the stage's ``inputlink_ordering_list`` property to one entry per input link. Each entry has a ``link_label`` from the table and the ``link_name`` of the link.
Labels are not case-sensitive. If the list does not name every input link exactly once, the SDK logs a warning and uses the default order.

.. skip: start 'shows configuration only; covered by unit tests'

.. code-block:: python

    >>> join = batch_flow.add_stage('Join', 'Join_Orders_Customers')
    >>> join.configuration.inputlink_ordering_list = [
    ...     {'link_label': 'Left', 'link_name': 'Link_Orders'},
    ...     {'link_label': 'Right', 'link_name': 'Link_Customers'},
    ... ]

.. skip: end


.. _preparing_data__batch__editing_stage_configuration:

Editing a Stage's Configuration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

All stages have configurable properties.
You can edit a stage's configuration through its corresponding ``configuration`` property.
This property returns an object containing all of that stage's properties. The configuration object supports both dot notation and bracket notation for editing.

.. Furthermore, the types of the properties depend on the types in the UI. For example, integer parameters will be integers where possible, checkboxes will be booleans where possible, and choices like dropdowns turn into enums.

.. code-block:: python

    >>> row_gen.configuration
    {
        "buf_mode": "default",
        "max_mem_buf_size": 3145728,
        ...
        "runtime_column_propagation": null,
        ...
        "records": 10,
        ...
    }
    >>> row_gen.configuration.records = 5
    >>> row_gen.configuration["runtime_column_propagation"] = False

Properties with a fixed set of choices are enums. You can set them with an enum member, such as ``AGGREGATOR.Method.hash``, or with its string value, such as ``'hash'``.


.. _preparing_data__batch__aggregator_calculations:

Configuring Aggregator Calculations
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

An Aggregator stage groups rows by its ``key_properties``. Its ``selection`` property sets what it does with each group: ``reduce`` calculates values from columns, ``rereduce`` recalculates summary columns, and ``countField`` counts rows.
Describe each calculation with the model classes in the ``complex_stages.aggregator`` module, or with dictionaries that use the same names.
A ``ReduceProperties`` item names one input column in ``reduce`` and the output column of each calculation, such as ``sum`` or ``max``.

.. skip: start 'shows configuration only; covered by unit tests'

.. code-block:: python

    >>> from ibm_watsonx_data_integration.services.datastage.models.enums import AGGREGATOR
    >>> from ibm_watsonx_data_integration.services.datastage.models.stage_models.complex_stages.aggregator import (
    ...     CountFieldProperties,
    ...     KeySubProperties,
    ...     ReduceProperties,
    ... )
    >>> totals = batch_flow.add_stage('Aggregator', 'Aggregator_Totals')
    >>> totals.configuration.key_properties = [KeySubProperties(key='GRP')]
    >>> totals.configuration.method = AGGREGATOR.Method.hash
    >>> totals.configuration.selection = AGGREGATOR.Selection.reduce
    >>> totals.configuration.reduce_properties = [
    ...     ReduceProperties(reduce='AMT', sum='AMT_SUM'),
    ...     ReduceProperties(reduce='QTY', max='QTY_MAX'),
    ... ]
    >>> counts = batch_flow.add_stage('Aggregator', 'Aggregator_Counts')
    >>> counts.configuration.key_properties = [KeySubProperties(key='GRP')]
    >>> counts.configuration.selection = AGGREGATOR.Selection.countField
    >>> counts.configuration.count_field_properties = [CountFieldProperties(countField='ROW_COUNT')]

.. skip: end


.. _preparing_data__batch__adding_comments_and_annotations:

Adding Comments and Annotations
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You can add comments and annotations to a flow by using the :py:meth:`BatchFlow.add_markdown_comment() <ibm_watsonx_data_integration.services.datastage.models.flow.batch_flow.BatchFlow.add_markdown_comment>` and :py:meth:`BatchFlow.add_annotation() <ibm_watsonx_data_integration.services.datastage.models.flow.batch_flow.BatchFlow.add_annotation>` methods.
A :py:class:`~ibm_watsonx_data_integration.services.datastage.models.flow.dag.MarkdownComment` can take Markdown strings to customize your text, and an :py:class:`~ibm_watsonx_data_integration.services.datastage.models.flow.dag.Annotation` has several configurable fields. These fields include ``bold``, ``italics``, ``font``, ``text_decoration``, ``background_color``, ``text_color``, ``vertical_align``, ``horizontal_align``, ``text_size``, and ``outline``.
You can also connect comments and annotations to stages. When the flow is generated, the stages will be surrounded by their connected comments and annotations.

.. code-block:: python

    >>> annotation = batch_flow.add_annotation("New Annotation")
    >>> annotation.bold = True
    >>> annotation.italics = True
    >>> annotation.font = "font-arial"
    >>> annotation.text_decoration = "underline"
    >>> annotation.background_color = "#1192E8"
    >>> annotation.text_color = "#DA1E28"
    >>> annotation.horizontal_align = "align-middle"
    >>> annotation.vertical_align = "align-center"
    >>> annotation.text_size = 18
    >>> annotation.connect_to(row_gen)
    >>> annotation.connect_to(peek)
