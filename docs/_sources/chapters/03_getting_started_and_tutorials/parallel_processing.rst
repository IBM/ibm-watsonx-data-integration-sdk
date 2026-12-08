.. _getting_started_and_tutorials__parallel_processing:

Processing a Collection in Parallel
====================================

Every collection in the SDK has a ``map()`` method that calls a function once for every item, spreading the calls over several threads. Examples of collections are ``Project.connections``, ``Project.flows`` and ``Project.jobs``. Use ``map()`` when the work for each item is slow, typically because it makes API calls.

Collecting Return Values
~~~~~~~~~~~~~~~~~~~~~~~~~

When your worker function returns a value (such as an API response or computed result), ``map()`` collects and returns the results in the exact same order as ``get_all()``:

.. skip: start

.. code-block:: python

    >>> def archive(connection):
    ...     connection.name = f'{connection.name} (archived)'
    ...     return project.update_connection(connection)
    >>> project.connections.map(archive, max_workers=4)
    [<Response [200]>, <Response [200]>, ...]

.. skip: end

Side-Effect Operations Without Return Values
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you do not need to collect a return list—for instance, when performing side effects such as printing names or logging details—your worker function does not need to return anything. You can simply call ``map()`` and ignore the returned list of ``None`` values:

.. skip: start

.. code-block:: python

    >>> def print_flow_name(flow):
    ...     print(flow.name)
    >>> project.flows.map(print_flow_name, flow_type='batch')
    [None, None, ...]

.. skip: end

Each item is passed to your function exactly once, and ``map()`` accepts the same filters as ``get_all()``:

.. skip: start

.. code-block:: python

    >>> project.flows.map(lambda flow: flow.name, flow_type='batch')
    ['Flow 1', 'Flow 2']

.. skip: end

``max_workers`` (default ``4``) limits how many calls run at the same time. Higher values send more requests at once and can run into the service's rate limits.

Errors
~~~~~~

By default, the first error (in collection order) is raised, and items that haven't started yet are skipped. To process every item, pass ``return_exceptions=True``: exceptions are then returned in place of results.

.. skip: start

.. code-block:: python

    >>> results = project.connections.map(archive, return_exceptions=True)
    >>> failed = [result for result in results if isinstance(result, Exception)]

.. skip: end

Retries
~~~~~~~

A retry override entered with ``retry_on_http_error()`` applies only to the thread that entered it, so enter it inside your function:

.. skip: start

.. code-block:: python

    >>> from ibm_watsonx_data_integration.common.retry import RetrySettings, retry_on_http_error
    >>> def archive(connection):
    ...     with retry_on_http_error(settings=RetrySettings(max_attempts=5)):
    ...         connection.name = f'{connection.name} (archived)'
    ...         return project.update_connection(connection)

.. skip: end

Threads
~~~~~~~

Your function runs on several threads at once. If it updates shared state, such as a list it appends to, protect that state with a lock, or return values and use the list that ``map()`` returns. Don't iterate a collection from several threads yourself: each thread gets every item, and a single iterator shared between threads raises ``ValueError: generator already executing``.
