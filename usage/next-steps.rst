Next Steps
==========

After the installation, you can do a test of the service with one of
the Thunderstorm collectors or with the Python API client. Refer to
:ref:`usage/what-is-thunderstorm:components`.

Configuration
-------------

The configuration file of the service is
``/etc/thunderstorm/thunderstorm.conf``. This file contains two
variables:

* ``THUNDERSTORM_ARGS`` contains the Thunderstorm flags.
* ``THOR_ARGS`` contains the THOR flags. Thunderstorm gives these flags
  to THOR.

The default configuration file is:

.. code-block:: bash

   # Configuration of the THOR Thunderstorm service
   # After a change, restart the service: systemctl restart thor-thunderstorm

   # Thunderstorm flags. For all flags, enter: /opt/nextron/thunderstorm/tools/thunderstorm --help
   # --host 0.0.0.0 lets collectors on other hosts connect.
   # To use TLS, add: --cert /path/to/cert.pem --key /path/to/key.pem
   THUNDERSTORM_ARGS="--host 0.0.0.0 --port 8080 --upload-dir /var/lib/thunderstorm/uploads --queue-storage /var/lib/thunderstorm/queue"

   # THOR flags. For all flags, enter: /opt/nextron/thunderstorm/thor-linux-64 --help long
   # For example, to send the scan results to a SIEM, add: --remote-log siem.local:514
   THOR_ARGS="--text /var/log/thunderstorm/thunderstorm.log --json /var/log/thunderstorm/thunderstorm.jsonl --log-append --no-html --no-csv"

After you change the configuration file, restart the service. Refer to
:ref:`usage/maintenance:restart the service`.

.. warning::
   If you remove ``--host 0.0.0.0``, Thunderstorm listens only on
   127.0.0.1. Then collectors on other hosts cannot connect.

Thunderstorm Flags
^^^^^^^^^^^^^^^^^^

The table that follows shows the Thunderstorm flags:

.. list-table::
   :header-rows: 1
   :widths: 35, 65

   * - Flag
     - Function
   * - ``--host``
     - IP address on which Thunderstorm listens (default ``127.0.0.1``)
   * - ``--port``
     - TCP port on which Thunderstorm listens (default ``8080``)
   * - ``--cert``
     - TLS certificate. If you do not set a certificate, Thunderstorm
       does not use TLS.
   * - ``--key``
     - Private key for the TLS certificate. This flag is necessary
       with ``--cert``.
   * - ``--upload-dir``
     - Directory for the samples that Thunderstorm keeps (refer to
       ``--store-samples-score``)
   * - ``--queue-storage``
     - Directory for the samples in the queue
   * - ``--store-samples-score``
     - Thunderstorm keeps samples with this score or a higher score in
       the upload directory (default ``200``: Thunderstorm does not
       keep samples, because the highest score is 100)
   * - ``--vfs-dir``
     - Directory in which Thunderstorm keeps the samples in the
       directory structure of the source hosts
   * - ``--result-cache-size``
     - Number of asynchronous results that Thunderstorm keeps for
       queries (default ``250000``, ``0`` disables the cache)
   * - ``--queue-warn-size``
     - Thunderstorm shows a warning when the queue contains more
       samples than this number (default ``50000``)
   * - ``--signature-update-interval``
     - Interval in hours for the automatic signature update
       (default ``24``, ``0`` disables the update)
   * - ``--debug``
     - Show debug messages in the service log

THOR Flags
^^^^^^^^^^

You can use most THOR flags in ``THOR_ARGS``. For a list of all THOR
flags, refer to the
`THOR manual <https://thor-manual.nextron-systems.com/en/latest/>`_ or
enter:

.. code-block:: console

   user@unix:~$ /opt/nextron/thunderstorm/thor-linux-64 --help long

The sections that follow show some useful THOR flags for THOR
Thunderstorm.

Forward Logs to SIEM or Analysis Cockpit
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To send the scan results to a SIEM, add the flag ``--remote-log`` to
``THOR_ARGS``:

.. code-block:: bash

   THOR_ARGS="--remote-log mysiem.local [...]"

For more information about the remote log flags, refer to the
`THOR manual <https://thor-manual.nextron-systems.com/en/latest/>`_.

Keep Samples on the Thunderstorm Server
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To keep the samples with a score of 60 (warning) or higher, add this
flag to ``THUNDERSTORM_ARGS``:

.. code-block:: bash

   THUNDERSTORM_ARGS="--store-samples-score 60 [...]"

To keep all samples, use ``--store-samples-score 0``.

Thunderstorm keeps the samples in the upload directory
(``/var/lib/thunderstorm/uploads``).

Custom Signatures
-----------------

THOR Thunderstorm can use your custom signatures. Put the custom
signatures in ``/opt/nextron/thunderstorm/custom-signatures``. The
procedure is the same as for a usual THOR installation. Refer to the
Custom Signatures chapter in the
`THOR manual <https://thor-manual.nextron-systems.com/en/latest/>`_.

To load the custom signatures, reload the service:

.. code-block:: console

   user@unix:~$ sudo systemctl reload thor-thunderstorm

Thunderstorm then restarts THOR. The service and the queue stay
available.

Log Output
----------

The scan results are in these files:

* ``/var/log/thunderstorm/thunderstorm.log`` (text)
* ``/var/log/thunderstorm/thunderstorm.jsonl`` (JSON)

To monitor the new scan results, enter:

.. code-block:: console

   user@unix:~$ sudo tail -f /var/log/thunderstorm/thunderstorm.log

The messages of the Thunderstorm service are in the systemd journal:

.. code-block:: console

   user@unix:~$ sudo journalctl -u thor-thunderstorm -f

Thunderstorm API Documentation
------------------------------

The web service contains the API documentation.

To see the API documentation, open the service URL, for example
:samp:`http://my-server:8080/`.

.. figure:: ../images/thor_thunderstorm_api.png
   :alt: Thunderstorm API Documentation

   Thunderstorm API Documentation

Test Submission
---------------

To do a test of the Thunderstorm service, make a small webshell sample.
Then send it to the service:

.. code:: bash

   #!/bin/bash
   echo "<%eval request(" > test.txt
   curl -X POST "http://my-server:8080/api/check" -F "file=@test.txt"

The service sends the scan result. The output that follows is shortened
and formatted:

.. code-block:: json

   [
     {
       "type": "THOR assessment",
       "meta": {
         "time": "2026-12-09T11:30:43.003047618Z",
         "level": "Alert",
         "module": "Filescan",
         "scan_id": "S-QDBDxi4QUuo-2",
         "hostname": "192.168.0.110"
       },
       "message": "Malicious file found",
       "score": 92,
       "subject": {
         "type": "file",
         "path": "test.txt",
         "extension": ".txt",
         "magic_header": "JSP",
         "hashes": {
           "md5": "2481bc6bb2d063522ef8b5d579fd97d7",
           "sha1": "4d40de75d7c8591d2ea59d3a000fb6cf58d97896",
           "sha256": "3b435df5076f6b1df7f2bc97cd86fbf7b479352e8c33960dfc4f1cbbe9b14fa7"
         },
         "size": 16
       },
       "reasons": [
         {
           "type": "reason",
           "summary": "YARA rule cknife_webshells_generic / Detects Cknife Webshell",
           "signature": {
             "score": 80,
             "rule_name": "cknife_webshells_generic"
           }
         }
       ],
       "reason_count": 9,
       "log_version": "v3.0.0"
     }
   ]

This test uses a synchronous submission to the API endpoint ``check``.
To send many samples, collectors usually use the endpoint
``checkAsync``. This endpoint does not send the scan result to the
source.

Test Submission Using the API Documentation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The status page on port 8080 has a link to the interactive API
documentation.
You can use it to send a first test sample.

.. figure:: ../images/thor_thunderstorm_api_documentation.png
   :alt: Link to API Documentation on Start Page

   Link to API Documentation on Start Page

#. Select the API function ``/api/check``.
#. Click "Try it out".
#. Select a sample and send it with the form.

.. figure:: ../images/thor_thunderstorm_api_check.png
   :alt: Test Sample Submission through API Documentation

   Test Sample Submission through API Documentation

The result is shown in a different text field.

Thunderstorm Collectors
-----------------------

Our GitHub repository contains Thunderstorm collectors for many
operating systems and architectures. We recommend the collectors
written in Go.

https://github.com/NextronSystems/thunderstorm-collector

The `release <https://github.com/NextronSystems/thunderstorm-collector/releases>`_
section of the repository contains compiled collector binaries.

For more information, refer to the
`README <https://github.com/NextronSystems/thunderstorm-collector/blob/master/go/README.md>`_
on GitHub.

Start the Collectors
^^^^^^^^^^^^^^^^^^^^

We recommend the configuration file
`config.yml <https://github.com/NextronSystems/thunderstorm-collector/blob/master/go/config.yml>`_
for the collection. This file limits the samples to applicable file
types and file sizes. Without this file, the collector sends all files.
Usually, this is not recommended.

To start a collector with this configuration file, use one of these
commands:

Windows (64 bit):

.. code-block:: doscon

   C:\nextron\thunderstorm>amd64-windows-thunderstorm-collector.exe -t config.yml

Linux (64 bit):

.. code-block:: console

   user@unix:~$ ./amd64-linux-thunderstorm-collector -t config.yml

Replace the name of the collector binary with the name of your
collector binary.

Performance Considerations for the Collection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In a THOR Thunderstorm setup, the Thunderstorm server scans the
samples. Thus, the load moves from the end systems to the Thunderstorm
server.

If you collect all files from an end system, the Thunderstorm server
must process many more samples. Thus, the scan time is much longer than
with the default configuration file of the collectors (``config.yml``).

For example, a Thunderstorm server with 40 CPU cores (40 threads)
processes the 400,000 files of a Windows 10 end system in 1 hour. With
the same server, the scan time for the files of 200 Windows 10 end
systems is up to 10 days.

With the hardware from
:ref:`usage/requirements:Hardware Requirements`, calculate with a
processing speed of ``250 samples per core per minute``.

We recommend the default configuration file ``config.yml`` of the
collectors. For more information, refer to the README on GitHub.

Thunderstorm API Client
-----------------------

We supply a free open source command line client for the Thunderstorm
service. The client is written in Python.

https://github.com/NextronSystems/thunderstormAPI

To install the client, enter:

.. code-block:: console

   user@unix:~$ pip install thunderstormAPI

Source Identification
---------------------

In the log file of THOR Thunderstorm, the hostname of each scan result
is not the hostname of the Thunderstorm server. By default, it is the
IP address of the source that sent the sample.

Each source can set a ``source`` value in the request. This value
replaces the hostname. Thus, the end systems can set their own values.

.. code-block:: console

   user@unix:~$ curl -X POST "http://myserver:8080/api/check?source=test" -F "file=@sample.exe"

Synchronous and Asynchronous Mode
---------------------------------

THOR Thunderstorm has two submission modes: a synchronous mode and an
asynchronous mode.

The default is the synchronous mode. In this mode, the source waits for
the scan result. If THOR does not find a threat, the result is empty.
If THOR finds a threat, the result contains the data about the threat.

In the asynchronous mode, the source does not wait for the scan result.
The source gets a receipt with an ID. Subsequently, the source can use
this ID to get the result. Use this mode when the scan results are not
necessary for the source and when the submission must be fast.

.. list-table::
   :header-rows: 1
   :widths: 25, 40, 35

   * -
     - Synchronous
     - Asynchronous
   * - Server API Endpoint
     - /api/check
     - /api/checkAsync
   * - ThunderstormAPI Client Parameter
     -
     - --asyn
   * - Advantage
     - Returns Scan Result
     - Faster Submission
   * - Disadvantage
     - Client waits for result of each sample
     - Client does not get the scan result immediately

In both modes, the Thunderstorm service keeps the samples in a queue
on the disk. Thunderstorm scans the samples when a thread is available.
To get the number of samples in the queue, use the endpoint
``/api/status``. The status page also shows this number.

When the service stops, the samples stay in the queue. When the
service starts again, Thunderstorm scans the samples in the queue.

Performance Tests
-----------------

The performance tests that follow show the differences between the two
submission modes.

In both modes, the server keeps the samples in the same queue and
scans them in the same way. In the synchronous mode, the client waits
for each scan result. Thus, the transmission time and the scan time
are the same. In the asynchronous mode, the client does not wait for
the scan results. Thus, the transmission is much faster.

.. list-table::
   :header-rows: 1
   :widths: 40, 30, 30

   * -
     - Synchronous
     - Asynchronous
   * - Client Transmission
     - 40 minutes
     - 18 minutes
   * - Server Processing
     -
     - 46 minutes
   * - Total Time
     - 40 minutes
     - 46 minutes

SSL/TLS
-------

We do not recommend SSL/TLS, because it decreases the submission
performance. But if the files go through networks with IDS/IPS
appliances, use SSL/TLS. Then the IDS does not show alerts and the IPS
does not stop the connections.

With SSL/TLS, the transmission time can be up to two times longer. This
changes with the average size of the samples, the submission frequency,
and the number of sources.

To use SSL/TLS, add the flags ``--cert`` and ``--key`` to
``THUNDERSTORM_ARGS``:

.. code-block:: bash

   THUNDERSTORM_ARGS="--cert /etc/thunderstorm/cert.pem --key /etc/thunderstorm/key.pem [...]"

The user ``thunderstorm`` must have read access to the two files.

.. note::
   By default, the thunderstormAPI client does not examine the server
   certificate. For this use, the primary function of SSL/TLS is to
   hide the malicious samples from IDS/IPS systems in the network. To
   examine the certificate, use the flag ``--verify`` of the client or
   the parameter ``verify`` of the API library.
