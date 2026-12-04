.. _access_control__api_keys:

API Keys
========

An API key is a unique code that is passed as a parameter to an API to identify the calling application or user.
API key management is a platform-level service in IBM Cloud that enables you to manage API keys under your account.
The SDK provides functionality to interact with the API key API.

.. _access_control__api_keys__listing_api_keys:

Listing API Keys
~~~~~~~~~~~~~~~~

In the SDK, API keys can be retrieved using the :py:attr:`Platform.api_keys <ibm_watsonx_data_integration.platform.Platform.api_keys>` property.
This property returns a :py:class:`~ibm_watsonx_data_integration.cpd_models.api_key_model.ApiKeys` object.

.. skip: start 'there are no api keys right now'

.. code-block:: python

    >>> platform.api_keys.get_all()
    [...ApiKey(...)...]

.. skip: end

.. _access_control__api_keys__creating_api_keys:

Creating API Keys
~~~~~~~~~~~~~~~~~

In the SDK, you can create an API key using
:py:meth:`Platform.create_api_key() <ibm_watsonx_data_integration.platform.Platform.create_api_key>`.
You must provide a ``name`` for the key. The ``owner`` is optional — it can be a
:py:class:`~ibm_watsonx_data_integration.cpd_models.service_id_model.ServiceID`,
:py:class:`~ibm_watsonx_data_integration.cpd_models.user_model.UserProfile`, or
:py:class:`~ibm_watsonx_data_integration.cpd_models.account_model.Account`.
If ``owner`` is not specified, it defaults to the current account the platform is operating on.

.. skip: start 'cant create api key in docs tests'

.. code-block:: python

    >>> service_id
    ServiceID(...)

    >>> # Create an API key for a specific owner
    >>> api_key = platform.create_api_key(name='my-api-key', owner=service_id, description='My API key')  # pragma: allowlist secret
    >>> api_key
    ApiKey(api_key_id='...', name='my-api-key', ...)

    >>> # Create an API key for the current account (owner defaults to platform.current_account)
    >>> api_key = platform.create_api_key(name='my-account-key')  # pragma: allowlist secret
    >>> api_key
    ApiKey(api_key_id='...', name='my-account-key', ...)

.. skip: end

.. _access_control__api_keys__updating_api_keys:

Updating API Keys
~~~~~~~~~~~~~~~~~

In the SDK, you can update an API key's ``name`` and ``description`` fields and then call
:py:meth:`Platform.update_api_key() <ibm_watsonx_data_integration.platform.Platform.update_api_key>`.

.. skip: start 'cant update api key in docs tests'

.. code-block:: python

    >>> api_key.name = 'new-name'
    >>> api_key.description = 'Updated description'
    >>> platform.update_api_key(api_key)
    <Response [200]>

.. skip: end

.. _access_control__api_keys__deleting_api_keys:

Deleting API Keys
~~~~~~~~~~~~~~~~~

In the SDK, you can delete an API key using
:py:meth:`Platform.delete_api_key() <ibm_watsonx_data_integration.platform.Platform.delete_api_key>`.

.. skip: start 'cant delete api key in docs tests'

.. code-block:: python

    >>> platform.delete_api_key(api_key)
    <Response [204]>

.. skip: end

.. _access_control__api_keys__locking_unlocking_api_keys:

Locking and Unlocking API Keys
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In the SDK, you can lock or unlock an API key using
:py:meth:`Platform.lock_api_key() <ibm_watsonx_data_integration.platform.Platform.lock_api_key>` and
:py:meth:`Platform.unlock_api_key() <ibm_watsonx_data_integration.platform.Platform.unlock_api_key>`.

.. skip: start 'cant lock api key in docs tests'

.. code-block:: python

    >>> platform.lock_api_key(api_key)
    <Response [204]>

    >>> platform.unlock_api_key(api_key)
    <Response [204]>

.. skip: end

.. _access_control__api_keys__enabling_disabling_api_keys:

Enabling and Disabling API Keys
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In the SDK, you can disable or enable an API key using
:py:meth:`Platform.disable_api_key() <ibm_watsonx_data_integration.platform.Platform.disable_api_key>` and
:py:meth:`Platform.enable_api_key() <ibm_watsonx_data_integration.platform.Platform.enable_api_key>`.

.. skip: start 'cant disable api key in docs tests'

.. code-block:: python

    >>> platform.disable_api_key(api_key)
    <Response [204]>

    >>> platform.enable_api_key(api_key)
    <Response [204]>

.. skip: end
