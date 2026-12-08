.. invisible-code-block: python

    >>> for policy in platform.policies.get_all():
    ...     if policy.description and policy.description.startswith('Test policy'):
    ...         _ = platform.delete_policy(policy)

.. _access_control__policies:

Policies
========

An IAM policy grants a subject (user, access group, service ID, or service) access to a set of resources.
The SDK provides functionality to create and delete policies on the watsonx.data integration platform.

This includes operations such as:
    * Listing all policies
    * Creating an access policy for a user, access group, or service ID
    * Creating a service-to-service authorization policy
    * Deleting a policy

.. _access_control__policies__listing_policies:

Listing all policies
~~~~~~~~~~~~~~~~~~~~


In the SDK, policies can be retrieved using the :py:attr:`Platform.policies <ibm_watsonx_data_integration.platform.Platform.policies>` property.
This property returns a :py:class:`~ibm_watsonx_data_integration.cpd_models.policy_model.Policies` object.

.. code-block:: python

    >>> platform.policies
    [Policy(id='...')...]


.. _access_control__policies__create_access_policy:

Creating an access policy
~~~~~~~~~~~~~~~~~~~~~~~~~

An access policy grants a subject (user, access group, or service ID) access to a specific service in the account.

In the UI, you can create a new access policy by navigating to **Manage -> Access (IAM) -> Users/Access groups/Service IDs -> Choose User/Access group/Service ID -> Access** and clicking **Assign access**.

.. image:: /_static/images/policies/create_access_policy.png
   :alt: Screenshot of the access policy creation form in the IBM Cloud UI
   :align: center
   :width: 100%

In the SDK, use the :py:meth:`Platform.create_policy() <ibm_watsonx_data_integration.platform.Platform.create_policy>` method.
The ``subject`` parameter accepts a :py:class:`~ibm_watsonx_data_integration.cpd_models.user_model.UserProfile`,
:py:class:`~ibm_watsonx_data_integration.cpd_models.access_groups_model.AccessGroup`, or
:py:class:`~ibm_watsonx_data_integration.cpd_models.service_id_model.ServiceID` object.

**For a user:**

.. code-block:: python

    >>> user = platform.users.get()
    >>> role = platform.roles.get(display_name='Viewer')
    >>> policy = platform.create_policy(
    ...     description='Test policy. Grant user Viewer access to atracker',
    ...     subject=user,
    ...     roles=role,
    ...     resource='atracker',
    ... )
    >>> policy
    Policy(id='...')

**For an access group:**

.. code-block:: python

    >>> access_group = platform.access_groups.get(name='Users')
    >>> role = platform.roles.get(display_name='Viewer')
    >>> policy = platform.create_policy(
    ...     description='Test policy. Grant access group Viewer access to atracker',
    ...     subject=access_group,
    ...     roles=role,
    ...     resource='atracker',
    ... )
    >>> policy
    Policy(id='...')

**For a service ID:**

.. code-block:: python

    >>> service_id = platform.service_ids.get()
    >>> role = platform.roles.get(display_name='Viewer')
    >>> policy = platform.create_policy(
    ...     description='Test policy. Grant service ID Viewer access to atracker',
    ...     subject=service_id,
    ...     roles=role,
    ...     resource='atracker',
    ... )
    >>> policy
    Policy(id='...')

.. note::
    The ``resource`` parameter is the IAM service name (e.g. ``'atracker'``, ``'cloud-object-storage'``).
    For the full list of valid service names, see
    `IAM service roles and actions <https://cloud.ibm.com/docs/iam?topic=iam-iam-service-roles-actions>`_.


.. _access_control__policies__create_service_policy:

Creating a service-to-service authorization policy
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A service-to-service authorization policy grants one IBM Cloud service access to another service instance.

In the UI, you can create a new authorization policy by navigating to **Manage -> Access (IAM) -> Authorizations** and clicking **Create**.

.. image:: /_static/images/policies/create_service_policy.png
   :alt: Screenshot of the authorization policy creation form in the IBM Cloud UI
   :align: center
   :width: 100%

In the SDK, use the :py:meth:`Platform.create_service_policy() <ibm_watsonx_data_integration.platform.Platform.create_service_policy>` method.
The ``subject`` is the source service name, ``roles`` is one or more service role CRNs, and ``resource`` is the target
:py:class:`~ibm_watsonx_data_integration.cpd_models.service_model.Service` instance.

.. code-block:: python

    >>> resource = platform.service_instances.get(name='Cloud Object Storage-7i')
    >>> policy = platform.create_service_policy(
    ...     description='Test policy. Allow atracker to write to Cloud Object Storage',
    ...     subject='atracker',
    ...     roles='crn:v1:bluemix:public:cloud-object-storage::::serviceRole:ObjectWriter',
    ...     resource=resource,
    ... )
    >>> policy
    Policy(id='...')

.. note::
    The ``roles`` parameter accepts a service role CRN string or a list of CRN strings.
    See `IAM roles <https://cloud.ibm.com/iam/roles>`_ for all available role CRNs.

.. note::
    The ``subject`` parameter is the IAM service name of the source service (e.g. ``'atracker'``).
    For the full list of valid service names, see `IAM service roles and actions <https://cloud.ibm.com/docs/iam?topic=iam-iam-service-roles-actions>`_.


.. _access_control__policies__delete_policy:

Deleting a policy
~~~~~~~~~~~~~~~~~

In the UI, you can delete a policy by clicking the three dots next to it and selecting **Remove**.

.. image:: /_static/images/policies/delete_policy.png
   :alt: Screenshot of the policy deletion in the IBM Cloud UI
   :align: center
   :width: 100%

To delete a policy using the SDK, first retrieve it from :py:attr:`Platform.policies <ibm_watsonx_data_integration.platform.Platform.policies>`,
then pass it to the :py:meth:`Platform.delete_policy() <ibm_watsonx_data_integration.platform.Platform.delete_policy>` method.

.. code-block:: python

    >>> platform.delete_policy(policy)
    <Response [204]>
