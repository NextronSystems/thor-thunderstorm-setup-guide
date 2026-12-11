What Is THOR Thunderstorm?
==========================

THOR Thunderstorm is a web service for THOR. It gets files (samples)
from other systems through a REST API. THOR scans each sample with
its signatures and writes the scan result.

Thus, you can scan files from systems on which you cannot start THOR,
for example:

* Systems with an operating system for which THOR is not available
* Systems with low performance
* Appliances and embedded systems
* Systems on which you must not install or start other software

This guide is for THOR 11. For THOR 10.7, some procedures are
different. Each of these procedures has a THOR 10.7 section.

Components
----------

.. list-table::
   :header-rows: 1
   :widths: 30, 70

   * - Component
     - Function
   * - Thunderstorm service
     - Gets the samples through the REST API and sends them to THOR.
       It keeps the samples in a queue until THOR scans them. It also
       shows a status page and the API documentation.
   * - THOR
     - Scans the samples. THOR writes the scan results to log files. It
       can also send them to a SIEM system.
   * - Thunderstorm collectors
     - Small programs that find files on the source systems and send
       them to the Thunderstorm service. You can select the file types,
       the file sizes, and the date of the files. The collectors are
       available for many operating systems and architectures. Refer to
       https://github.com/NextronSystems/thunderstorm-collector.
   * - Thunderstorm API client
     - A Python module and command line tool that sends samples to the
       Thunderstorm service. Refer to
       https://github.com/NextronSystems/thunderstormAPI.

The THOR package for Linux contains THOR and the Thunderstorm service
(``tools/thunderstorm``). Thus, a THOR Thunderstorm installation is
a full THOR installation.

Procedure
---------

#. A collector or a different client sends a sample to the Thunderstorm
   service.
#. The Thunderstorm service sends the sample to THOR.
#. THOR scans the sample and writes the scan result to the log files.
#. In the synchronous mode, the Thunderstorm service sends the scan
   result to the client. In the asynchronous mode, the client can get
   the scan result from the service at a different time.

For more information about the two modes, refer to
:ref:`usage/next-steps:synchronous and asynchronous mode`.

Installation Types
------------------

You can install THOR Thunderstorm in two ways:

* As a systemd service on Linux. Refer to
  :ref:`usage/install-thunderstorm-service:install thunderstorm service`.
* As a container. Refer to
  :ref:`usage/deploy-thunderstorm-container:deploy thunderstorm as a container`.
