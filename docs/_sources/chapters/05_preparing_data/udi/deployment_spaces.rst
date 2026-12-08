.. _preparing_data__udi__deployment_spaces:

Deployment Spaces
=================

UDI flows can be promoted from projects to deployment spaces for production use.
Promote only a flow that has been saved and successfully run in its source project. The promotion
copies the flow definition; it does not turn an existing project job into a space job.

Before Promoting
~~~~~~~~~~~~~~~~

Before promoting a flow, verify that the target space has access to every dependency used by the
flow: connections, referenced assets, embedding models, and destination services. If the flow uses
parameter sets or environment-specific values, set the production values in the target context
before starting a job there.

Use ``duplicate_action='REPLACE'`` only when replacing the existing flow in the target space is
intentional. Use ``'IGNORE'`` when an existing flow must remain unchanged, or ``'RENAME'`` to let
the service create a uniquely named copy.

Listing Available Spaces
~~~~~~~~~~~~~~~~~~~~~~~~

Spaces are platform-level resources (similar to projects) that serve as deployment targets for flows.
To list all available deployment spaces, use the
:py:attr:`Platform.spaces <ibm_watsonx_data_integration.platform.Platform.spaces>` property:

.. skip: start

.. code-block:: python

    >>> for space in platform.spaces:
    ...     print(f"{space.name}: {space.space_id}")
    Production Space: 12345-abcde-67890
    Development Space: 98765-fghij-43210
    >>> prod_space = platform.spaces.get(space_id='12345-abcde-67890')
    >>> prod_space
    Space(name='Production Space', space_id='12345-abcde-67890')

.. skip: end

Promoting to a Space
~~~~~~~~~~~~~~~~~~~~

To promote a flow from a project to a deployment space, use the
:py:meth:`UDIFlow.promote_to_space() <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.promote_to_space>` method:

.. skip: start

.. code-block:: python

    >>> promotion_response = my_flow.promote_to_space(
    ...     target_space_id='12345-abcde-67890',
    ...     flow_name='Production Flow',
    ...     description='Flow promoted to production',
    ...     duplicate_action='REPLACE',  # Also supported: 'RENAME' or 'IGNORE'
    ... )
    >>> promotion_response['flow_id']
    'promoted-flow-id-123'

.. skip: end

Running in a Space
~~~~~~~~~~~~~~~~~~

After promoting a flow to a space, you need to work with the space directly to create and run jobs.
The promotion response contains the ``flow_id`` and ``space_id`` needed to interact with the space-based flow.

.. note::
    Space-based jobs are managed separately from project-based jobs. Use the space's job
    management APIs directly rather than mixing project and space contexts.

.. tip::
    Keep the project flow as the editable source of truth. Promote a new version after testing
    changes, rather than modifying a production copy without retaining its source definition.
