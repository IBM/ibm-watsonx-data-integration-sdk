.. _getting_started_and_tutorials__platform:

Platform
========

To interact with the watsonx.data integration platform, instantiate the :py:class:`ibm_watsonx_data_integration.platform.Platform` class.

The ``Platform`` object serves as the entry point for accessing all major functionality in the SDK, including service instances, environments, flows, and more.

You must provide a valid authentication object (such as an instance of :py:class:`ibm_watsonx_data_integration.common.auth.IAMAuthenticator`) when initializing the platform object.

The recommended way to specify your deployment region is via the ``region`` parameter, which accepts an
:py:class:`~ibm_watsonx_data_integration.common.constants.IBMCloudRegion` or
:py:class:`~ibm_watsonx_data_integration.common.constants.AWSRegion` enum value and sets all required URLs automatically.

.. skip: start 'production url usage'

.. code-block:: python

    >>> from ibm_watsonx_data_integration.platform import Platform
    >>> from ibm_watsonx_data_integration.common.constants import IBMCloudRegion, AWSRegion
    >>>
    >>> # IBM Cloud SaaS
    >>> platform = Platform(auth, region=IBMCloudRegion.TORONTO)
    >>>
    >>> # AWS deployment
    >>> platform = Platform(auth, region=AWSRegion.US_EAST)

.. skip: end

Once you have created the ``Platform`` object, you can begin interacting with the watsonx.data integration platform.

.. note::
    When connecting to an on-premises deployment, specify your cluster's URL using the ``base_url`` parameter and provide your authenticator object through the ``auth`` parameter as usual.
