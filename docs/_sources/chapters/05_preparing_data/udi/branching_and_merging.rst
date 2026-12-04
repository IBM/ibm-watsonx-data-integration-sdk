.. _preparing_data__udi__branching_and_merging:

Branching and Merging
=====================

UDI flows support conditional branching and merging, allowing you to create complex data processing pipelines
that route data through different processing paths based on conditions.

Creating a Branching Operator
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To create a branching operator, use the :py:meth:`UDIFlow.add_operator() <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.add_operator>`
method with ``operator_type='branching'``. This returns a :py:class:`~ibm_watsonx_data_integration.services.udi.models.branch_model.BranchingOperator`
instance that allows you to add conditional branches.

.. skip: start

.. code-block:: python

    >>> quality_branch = my_flow.add_operator('branching', name='Quality-Based Processing')
    >>> quality_branch
    BranchingOperator(name='Quality-Based Processing', branches=0)

.. skip: end

Adding Branches
~~~~~~~~~~~~~~~

Use the :py:meth:`BranchingOperator.add_branch() <ibm_watsonx_data_integration.services.udi.models.branch_model.BranchingOperator.add_branch>`
method to add conditional branches. Each branch requires a condition expression and can optionally have a label and merge link name.

.. skip: start

.. code-block:: python

    >>> high_quality = quality_branch.add_branch(
    ...     condition='docq_total_words >= 100',
    ...     label='High Quality',
    ...     merge_link_name='high_quality_link'
    ... )
    >>> high_quality.add_operator('chunker', chunk_size=1000, chunk_overlap=200)
    BaseOperator(type='chunker', ...)
    >>> high_quality.add_operator('embeddings')
    BaseOperator(type='embeddings', ...)
    >>> low_quality = quality_branch.add_branch(
    ...     condition='docq_total_words < 100',
    ...     label='Low Quality',
    ...     merge_link_name='low_quality_link'
    ... )
    >>> low_quality.add_operator('doc_quality')
    BaseOperator(type='doc_quality', ...)
    >>> low_quality.add_operator('chunker', chunk_size=500, chunk_overlap=100)
    BaseOperator(type='chunker', ...)

.. skip: end

.. note::
    Condition expressions use feature names produced by upstream operators. For example,
    ``docq_total_words`` is emitted by the ``doc_quality`` operator. Inspect the ``features``
    field of an :py:class:`~ibm_watsonx_data_integration.services.udi.models.operator_model.OperatorMetadata`
    entry to see what features an operator exposes.

Merging Branches
~~~~~~~~~~~~~~~~

After branching, you can merge the branches back together using a merge operator. The merge operator combines
data from multiple branches into a single stream.

.. skip: start

.. code-block:: python

    >>> merge_op = my_flow.add_operator('merge', merge_type='rows')
    >>> merge_op
    BaseOperator(type='merge', ...)
    >>> my_flow.add_operator('milvusdb_cp4d')
    BaseOperator(type='milvusdb_cp4d', ...)
    >>> project.update_flow(my_flow)
    <Response [200]>

.. skip: end

Nested Branching
~~~~~~~~~~~~~~~~

A branch can contain a nested branching operator. Use
:py:meth:`Branch.add_branching() <ibm_watsonx_data_integration.services.udi.models.branch_model.Branch.add_branching>`
for a cleaner API:

.. skip: start

.. code-block:: python

    >>> main_branch = my_flow.add_operator('branching', name='Main Branch')
    >>> high_quality = main_branch.add_branch(condition='quality_score >= 0.8')
    >>> nested_branch = high_quality.add_branching(name='Content Type Branch')
    >>> expense_branch = nested_branch.add_branch(condition='type == \'expense\'')
    >>> expense_branch.add_operator('embeddings')
    BaseOperator(type='embeddings', ...)
    >>> invoice_branch = nested_branch.add_branch(condition='type == \'invoice\'')
    >>> invoice_branch.add_operator('doc_quality')
    BaseOperator(type='doc_quality', ...)

.. skip: end

Complete Branching Example
~~~~~~~~~~~~~~~~~~~~~~~~~~

Here's a complete example showing a UDI flow with branching and merging:

.. skip: start

.. code-block:: python

    >>> branching_flow = project.create_flow(name='Branching Flow', flow_type='udi')
    >>> branching_flow.add_operator('ingest_cpd_assets', data_assets=asset_ids)
    >>> branching_flow.add_operator('extract_cpd', ocr_mode='disabled')
    >>> branching_flow.add_operator('doc_quality')
    >>> quality_branch = branching_flow.add_operator('branching', name='Quality-Based Processing')
    >>> high_quality = quality_branch.add_branch(
    ...     condition='docq_total_words >= 100',
    ...     label='High Quality',
    ...     merge_link_name='high_quality_link'
    ... )
    >>> high_quality.add_operator('chunker', chunk_size=1000, chunk_overlap=200, chunk_type='watsonx')
    BaseOperator(type='chunker', ...)
    >>> high_quality.add_operator('embeddings', name='High Quality Embeddings')
    BaseOperator(type='embeddings', ...)
    >>> low_quality = quality_branch.add_branch(
    ...     condition='docq_total_words < 100',
    ...     label='Low Quality',
    ...     merge_link_name='low_quality_link'
    ... )
    >>> low_quality.add_operator('doc_quality', name='Re-check Quality')
    BaseOperator(type='doc_quality', ...)
    >>> low_quality.add_operator('chunker', chunk_size=500, chunk_overlap=100)
    BaseOperator(type='chunker', ...)
    >>> low_quality.add_operator('embeddings', name='Low Quality Embeddings')
    BaseOperator(type='embeddings', ...)
    >>> branching_flow.add_operator('merge', merge_type='rows')
    >>> project.update_flow(branching_flow)
    <Response [200]>
    >>> project.delete_flow(branching_flow)
    <Response [...]>

.. skip: end

.. note::
    - Branch conditions use feature names from upstream operators (e.g., ``docq_total_words`` from ``doc_quality`` operator)
    - The ``merge_link_name`` parameter helps identify which branch data came from when merging
    - Branches are evaluated in the order they are added
    - Each branch can have its own sequence of operators
