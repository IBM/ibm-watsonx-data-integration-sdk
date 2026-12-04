.. _preparing_data__udi__settings:

UDI Settings
============

UDI settings store project-wide configuration shared across all UDI flows — including
the default embedding model, Milvus connection, and environment variables.
Settings are managed through the
:py:class:`~ibm_watsonx_data_integration.services.udi.models.udi_settings_model.UDISettings`
model.

The SDK provides the following functionality:

* Retrieving settings
* Updating settings
* Configuring the default embedding model
* Discovering available embedding models
* Configuring the Milvus connection
* Managing environment variables

Current Runtime Configuration Scope
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The public UDI settings model currently supports project-wide embedding-model selection, Milvus
connection settings, and environment variables. The UDI integration tests associate watsonx.ai
Runtime with a project programmatically through the SDK's protected project API client; see
:ref:`preparing_data__udi__flows` for the prerequisite. Document Set storage, Spark runtime
settings, and a public typed API for runtime association are not yet exposed as dedicated UDI
settings methods.

.. _preparing_data__udi__settings__retrieving:

Retrieving Settings
~~~~~~~~~~~~~~~~~~~~

Access UDI project settings through the
:py:attr:`Project.udi_settings <ibm_watsonx_data_integration.cpd_models.project_model.Project.udi_settings>`
property, which returns a
:py:class:`~ibm_watsonx_data_integration.services.udi.models.udi_settings_model.UDISettings`
instance:

.. skip: start

.. code-block:: python

    >>> settings = project.udi_settings
    >>> settings
    UDISettings(embeddings_model_id=..., ...)
    >>> settings.embeddings_model_id
    'ibm/slate-125m-english-rtrvr'

.. skip: end

.. _preparing_data__udi__settings__updating:

Updating Settings
~~~~~~~~~~~~~~~~~~

Modify attributes on the
:py:class:`~ibm_watsonx_data_integration.services.udi.models.udi_settings_model.UDISettings`
object, then call
:py:meth:`Project.update_udi_settings() <ibm_watsonx_data_integration.cpd_models.project_model.Project.update_udi_settings>`
to persist:

.. skip: start

.. code-block:: python

    >>> settings = project.udi_settings
    >>> settings.embeddings_model_id = 'ibm/slate-125m-english-rtrvr'
    >>> project.update_udi_settings(settings)
    <Response [200]>

.. skip: end

.. _preparing_data__udi__settings__embedding_model:

Configuring the Default Embedding Model
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``embeddings_model_id`` field sets the default embedding model used by the ``embeddings``
operator in all UDI flows in the project.

To discover models available in your environment, use the
:py:attr:`UDIFlow.embedding_models <ibm_watsonx_data_integration.services.udi.models.flow_model.UDIFlow.embedding_models>`
property. By default, the collection requests models with the ``function_embedding`` capability:

.. skip: start

.. code-block:: python

    >>> embedding_models = my_flow.embedding_models.get_all(limit=10)
    >>> for model in embedding_models:
    ...     print(model.model_id, '-', model.label)
    ibm/slate-125m-english-rtrvr - IBM Slate 125M English Retriever
    ibm/slate-30m-english-rtrvr - IBM Slate 30M English Retriever

.. skip: end

You can filter further by passing request parameters to the collection:

.. skip: start

.. code-block:: python

    >>> ibm_models = my_flow.embedding_models.get_all(filters='function_embedding,provider_ibm')
    >>> for model in ibm_models:
    ...     print(model.model_id, '-', model.label)
    ibm/slate-125m-english-rtrvr - IBM Slate 125M English Retriever

.. skip: end

Set the chosen model as the project default:

.. skip: start

.. code-block:: python

    >>> settings = project.udi_settings
    >>> settings.embeddings_model_id = 'ibm/slate-125m-english-rtrvr'
    >>> project.update_udi_settings(settings)
    <Response [200]>

.. skip: end

.. _preparing_data__udi__settings__milvus:

Configuring the Milvus Connection
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``milvus_connection`` field sets the default Milvus connection used by ``milvusdb_cp4d``
operators in the project. Set it to a dictionary containing the ``connection_id``:

.. skip: start

.. code-block:: python

    >>> settings = project.udi_settings
    >>> settings.milvus_connection = {'connection_id': 'your-milvus-connection-id'}
    >>> project.update_udi_settings(settings)
    <Response [200]>

.. skip: end

.. TODO: Simplify this API so users can pass a Connection object or a bare connection ID string
   directly, without having to construct the ``{'connection_id': ...}`` dict manually.
   See :py:class:`~ibm_watsonx_data_integration.cpd_models.connections_model.Connection`.

.. _preparing_data__udi__settings__env_vars:

Managing Environment Variables
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``environment_variables`` field is a dictionary of key-value pairs injected into the
execution environment of all UDI flows in the project:

.. skip: start

.. code-block:: python

    >>> settings = project.udi_settings
    >>> settings.environment_variables['LOG_LEVEL'] = 'DEBUG'
    >>> settings.environment_variables['MAX_WORKERS'] = '4'
    >>> project.update_udi_settings(settings)
    <Response [200]>

.. skip: end

.. _preparing_data__udi__settings__api_reference:

API Reference
~~~~~~~~~~~~~

* :py:class:`~ibm_watsonx_data_integration.services.udi.models.udi_settings_model.UDISettings`
* :py:class:`~ibm_watsonx_data_integration.services.udi.models.embedding_model.EmbeddingModel`
* :py:class:`~ibm_watsonx_data_integration.services.udi.models.embedding_model.EmbeddingModels`
