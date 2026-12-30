PBKDF2 Credential Data Access Provider Plugin
=============================================

.. image:: https://img.shields.io/badge/quality-demo-red
    :target: https://curity.io/resources/code-examples/status/

.. image:: https://img.shields.io/badge/availability-source-blue
    :target: https://curity.io/resources/code-examples/status/

This repository contains code for a demo Data Access Provider (DAP) plugin for the Curity Identity Server. Note the Curity Identity Server supports PBKDF2 hashing and the purpose of this plugin is to show how you can use a DAP to implement custom credential validation. You can find this approach useful also when you need to implement more complex credential management. For example, to store the credential in multiple data sources.

Since version 11.5.0 of the Curity Identity Server you can implement Password Transformer Plugins. Use a transformer plugin if you only need to transform the password value using a hashing algorithm not normally available in the Curity Identity Server. See the `Hardened Hashing Plugin <https://curity.io/resources/learn/hardened-hashing-plugin/>`_ tutorial for an example.

You should configure this DAP in addition to a full-featured DAP, that can fetch the hashed password from the database. You should configure all credential managers that will use this DAP with the ``plaintext`` setting (see below), so that the plugin takes care of the validation.

Building the Plugin
~~~~~~~~~~~~~~~~~~~

Build the plugin by running ``./gradlew build``. This will produce a JAR file in the ``build/libs`` directory, which can be installed.

Installing the Plugin
~~~~~~~~~~~~~~~~~~~~~

To install the plugin, copy the compiled JAR into ``${IDSVR_HOME}/usr/share/plugins/${pluginGroup}`` on each node, including the admin node. For more information about installing plugins, refer to the plugins `documentation <https://curity.io/docs/identity-server/developer-guide/plugins/index.html#plugin-installation>`_.

Configuration
~~~~~~~~~~~~~

First, configure a data source to fetch the attribute which contains the password hash. The demo assumes that the attribute will be held in the ``attributes`` field. For example, in the below configuration of a JDBC data source, the hashed password is kept in the ``attributes`` field of the ``credentials`` table. Thus the contents of the table is loaded as attributes made available to the plugin.

.. figure:: images/update-datasource.png
    :align: center
    :width: 600px

Next, create a new data source with the type ``Pbkdf2 Credential``. Select the previously configured data source as attribute source. Set the algorithm parameters and the name of the field in ``attributes`` that contains the password hash.

.. figure:: images/new-plugin.png
    :align: center
    :width: 600px

.. figure:: images/plugin-config.png
    :align: center
    :width: 600px

Then, configure a ``Credential Manager`` to use the new credential DAP (under **Facilities** -> **Credential Managers**). Either modify an existing manager or create a new one. The manager should use the ``plaintext`` algorithm and the credential dap as Data source.

.. figure:: images/credential-manager.png
    :align: center
    :width: 600px

Finally, use the Credential Manager with an component that needs to verify credentials. For example, you can use the Credential Manager in an `username and password authenticator<https://curity.io/resources/learn/username-password-authenticator/>`_.

Limitations
~~~~~~~~~~~

This demo plugin implements only the verification part of the Credentials Data Access Provider. It is not able to modify credentials. To do so, you would need to implement the `CredentialsStoringDataAccessProvider <https://curity.io/docs/idsvr-java-plugin-sdk/latest/se/curity/identityserver/sdk/datasource/CredentialStoringDataAccessProvider.html>`_ interface.

Data Format
~~~~~~~~~~~

The plugin assumes that the hash is stored in this format:

``<Base64(salt)>:<Base64(hash)>``

For example:

``EHuGEOTebG0donCRunK3AelIkLvKlpJohXpeFKYJYqP80HPE/PaBuf+VvF5HbRU5A3rbOLMLaBVacRkli6l7MQ==:3pyfz3Mq4WOvv350xSVWnK8g6NBuWrN115DAUJ6OwPtx9p5mLVzu7SWhHWcEa816m0q7ymFcW5fRyd9s3pIIsA==``

Which represents first the salt and then the hash from the password "``1234``" with ``SHA1``, ``10000`` iterations and ``512`` bits of key length.

If you have configured your data source to return all attributes (including password hash), keep in mind that if you use the attribute data source again, e.g., for a claims provider, you will get the hash there as well.

Contributing
~~~~~~~~~~~~

Pull requests are welcome. To do so, just fork this repo, and submit a pull request.

License
~~~~~~~

The files and resources maintained in this repository are licensed under the `Apache 2 license <LICENSE>`_.

More Information
~~~~~~~~~~~~~~~~

Please visit `curity.io <https://curity.io/>`_ for more information about the Curity Identity Server.

Copyright (C) 2026 Curity AB.
