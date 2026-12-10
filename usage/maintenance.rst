Maintenance
===========

This chapter is for THOR 11.

Location of the Components
--------------------------

The table that follows shows the paths of the THOR Thunderstorm
components:

.. list-table::
   :header-rows: 1
   :widths: 30, 70

   * - Component
     - Path
   * - Service
     - thor-thunderstorm
   * - Configuration
     - /etc/thunderstorm/thunderstorm.conf
   * - THOR, Signatures, and License
     - /opt/nextron/thunderstorm
   * - Uploaded Samples and Queue
     - /var/lib/thunderstorm (you can change this path in the configuration)
   * - Scan Results
     - /var/log/thunderstorm (you can change this path in the configuration)
   * - Service Log
     - ``journalctl -u thor-thunderstorm``

Restart the Service
-------------------

To restart the THOR Thunderstorm service, enter:

.. code-block:: console

   nextron@thunder:~$ sudo systemctl restart thor-thunderstorm.service

When the service stops, Thunderstorm writes the samples in the queue to
``/var/lib/thunderstorm/queue``. When the service starts again,
Thunderstorm scans these samples. Thus, the samples in the queue stay
available.

While THOR loads the signatures, Thunderstorm does not accept samples.
This procedure can continue for some minutes.

Examine the Service Status
--------------------------

To find a problem, use these commands.

To find out if the service operates, enter:

.. code-block:: console

   nextron@thunder:~$ sudo systemctl status thor-thunderstorm.service
   ● thor-thunderstorm.service - THOR Thunderstorm Server
        Loaded: loaded (/etc/systemd/system/thor-thunderstorm.service; enabled; preset: enabled)
        Active: active (running) since Wed 2026-12-09 11:28:39 UTC; 17h ago
      Main PID: 714 (thunderstorm)

To show the last messages of the service, enter:

.. code-block:: console

   nextron@thunder:~$ sudo journalctl -u thor-thunderstorm -n 100

To show the last scan results, enter:

.. code-block:: console

   nextron@thunder:~$ sudo tail /var/log/thunderstorm/thunderstorm.log

To find out if the service listens on a port, enter:

.. code-block:: console

   nextron@thunder:~$ sudo ss -ltnp | grep thunderstorm

Update
------

The installer installs the update script ``thunderstorm-update``.
There are two update procedures.

Update the Signatures
^^^^^^^^^^^^^^^^^^^^^

Thunderstorm updates the signatures automatically at intervals of 24
hours. To change the interval, use the Thunderstorm flag
``--signature-update-interval``. Refer to
:ref:`usage/next-steps:configuration`.

To update the signatures immediately, enter:

.. code-block:: console

   user@unix:~$ sudo thunderstorm-update
   [...]
   Updating the signatures ...
   [...]
   The signatures are up to date.
   To upgrade THOR and the signatures, enter: thunderstorm-update full

The script reloads the service. Thunderstorm then restarts THOR to
load the new signatures. The service and the queue stay available.

Upgrade THOR and the Signatures
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To upgrade THOR, Thunderstorm, and the signatures, enter:

.. code-block:: console

   user@unix:~$ sudo thunderstorm-update full
   [...]
   Stopping the Thunderstorm service ...
   Upgrading THOR and the signatures ...
   [...]
   Starting the Thunderstorm service ...
   THOR and the signatures are up to date.

The script stops the service, upgrades THOR, and starts the service
again. The script upgrades only to THOR 11 versions.

Replace the License
-------------------

To use a new license, do these steps:

#. Copy the new license file to ``/opt/nextron/thunderstorm``.
#. Remove the license file that you replace from
   ``/opt/nextron/thunderstorm``.
#. Restart the service. Refer to
   :ref:`usage/maintenance:restart the service`.

.. note::
   THOR uses the first correct license that it finds. If there are two
   correct license files, THOR can use the license with the lower quota
   (samples in each hour).
