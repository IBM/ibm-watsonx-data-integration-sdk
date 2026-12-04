.. _preparing_data__udi__operators__custom:

Custom Operators
================

.. warning::
    Custom operators are currently available only in **IBM Software deployments**. They are not
    available in SaaS because of a security restriction. Do not use the APIs in this page for a
    SaaS project.

Custom operators are Python files uploaded to a project that extend the set of built-in operator
types available in UDI flows. They are project-level resources that can be used across multiple flows.

Listing Custom Operators
~~~~~~~~~~~~~~~~~~~~~~~~

Use the
:py:attr:`Project.custom_operators <ibm_watsonx_data_integration.cpd_models.project_model.Project.custom_operators>`
property to list all custom operators registered in the project:

.. skip: start

.. code-block:: python

    >>> for op in project.custom_operators:
    ...     print(op.name, '-', op.status)
    hello_world - active

.. skip: end

The :py:class:`~ibm_watsonx_data_integration.services.udi.models.custom_operator_model.CustomOperators`
collection provides access to all custom operators with support for filtering and iteration.

Uploading Custom Operators
~~~~~~~~~~~~~~~~~~~~~~~~~~

Use
:py:meth:`Project.upload_custom_operator() <ibm_watsonx_data_integration.cpd_models.project_model.Project.upload_custom_operator>`
to upload a Python operator file. Optionally include a dependency archive or package archive:

.. skip: start

.. code-block:: python

    >>> custom_op = project.upload_custom_operator(
    ...     name='my_custom_operator',
    ...     file_path='/path/to/operator.py',
    ...     dependency='/path/to/dependencies.tar.gz'
    ... )
    >>> custom_op.name
    'my_custom_operator'

.. skip: end

Using Custom Operators in a Flow
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Once uploaded, reference a custom operator in a flow by its name, exactly like any built-in
operator type:

.. skip: start

.. code-block:: python

    >>> custom_op = my_flow.add_operator('my_custom_operator', param1='value1')
    >>> custom_op
    <BaseOperator(type='my_custom_operator', ...)>

.. skip: end

Deleting Custom Operators
~~~~~~~~~~~~~~~~~~~~~~~~~

Use
:py:meth:`Project.delete_custom_operator() <ibm_watsonx_data_integration.cpd_models.project_model.Project.delete_custom_operator>`
to remove a custom operator from the project:

.. skip: start

.. code-block:: python

    >>> op = project.custom_operators.get(name='my_custom_operator')
    >>> response = project.delete_custom_operator(op)
    >>> response.ok
    True

.. skip: end
