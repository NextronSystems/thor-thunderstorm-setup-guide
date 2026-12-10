Requirements
============

Supported Operating Systems
---------------------------

THOR Thunderstorm operates on Linux systems with systemd. The
architecture of the system must be x86_64 or aarch64 (ARM64).

These operating system versions are the minimum versions for THOR
Thunderstorm:

* RHEL 7
* CentOS 7
* SuSE SLES 12.2
* Ubuntu 16
* Debian 9

License Requirements
--------------------

THOR Thunderstorm operates only with a service license. For more
information, refer to
:ref:`usage/install-thunderstorm-service:get a service license`.

Hardware Requirements
---------------------

The hardware requirements change with the number of samples that the
service must process in each minute.

If the service gets only a small number of samples in each minute, a
system with two CPU cores can be sufficient. For thousands of
samples in each minute, use a system with many CPU cores, sufficient
RAM, and an SSD. The SSD makes the queue for asynchronous
samples faster.

.. list-table::
   :header-rows: 1

   * - Component
     - Minimum
     - Recommended
   * - CPU
     - 2 CPU Cores
     - 12+ CPU Cores
   * - Memory
     - 2 GB of RAM
     - 16 GB of RAM
   * - Disk Space (sample queue)
     - 5 GB Hard Disk Drive
     - 1 TB Solid State Drive

Network Connections
-------------------

For a list of our update servers and license servers, refer to
https://www.nextron-systems.com/hosts/.

Web UI and Sample Submission
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The THOR Thunderstorm service listens on port 8080/tcp. You can change
the port. You can also use HTTPS. For more information, refer to
:ref:`usage/next-steps:configuration`.

Installation and Update
^^^^^^^^^^^^^^^^^^^^^^^

The installer and the update functions connect to these servers:

.. list-table::
   :header-rows: 1
   :widths: 50, 50

   * - Remote Server
     - Port
   * - update1.nextron-systems.com
     - 443/tcp
   * - update2.nextron-systems.com
     - 443/tcp
   * - raw.githubusercontent.com (installer only)
     - 443/tcp

The container deployment also connects to ``cloud.nextron-systems.com``
(443/tcp).
