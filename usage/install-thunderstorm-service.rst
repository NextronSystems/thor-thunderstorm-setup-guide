Install Thunderstorm Service
============================

This chapter is for THOR 11. For THOR 10.7, refer to
:ref:`usage/install-thunderstorm-service:install thunderstorm for thor 10.7`.

Get a Service License
---------------------

THOR Thunderstorm operates only with a license of the type
``THOR Thunderstorm``. You can get this license type in the Customer
Portal.

.. figure:: ../images/license_generation.png
   :alt: Thunderstorm License Type in Customer Portal

   Thunderstorm License Type in Customer Portal

Download Thunderstorm Installer Script
--------------------------------------

The installer script ``thunderstorm-installer.sh`` is in our GitHub
repository:

https://github.com/NextronSystems/nextron-helper-scripts/tree/master/thunderstorm

To download the installer script, enter:

.. code-block:: console

   user@unix:~$ wget https://raw.githubusercontent.com/NextronSystems/nextron-helper-scripts/master/thunderstorm/thunderstorm-installer.sh
   user@unix:~$ chmod +x thunderstorm-installer.sh

.. warning::
   Scripts from the internet can cause damage to your system. Examine
   the script before you start it.

Install Required Packages
-------------------------

The installer script uses the tools ``wget`` and ``unzip``. To find
out if these tools are installed, enter:

.. code-block:: console

   user@unix:~$ which wget unzip
   /usr/bin/wget
   /usr/bin/unzip

If the output does not show the two tools, install them with one of
these commands:

.. code-block:: console

   user@unix:~$ sudo apt install wget unzip

.. code-block:: console

   user@unix:~$ sudo yum install wget unzip

On RHEL 8 and higher versions, the command ``yum`` starts ``dnf``.

.. code-block:: console

   user@unix:~$ sudo zypper install wget unzip

Start Thunderstorm Installer Script
-----------------------------------

#. Put the license file (``*.lic``) in the current working directory.
   The installer script must be in the same directory.
#. Start the installer script:

   .. code-block:: console

      user@unix:~$ sudo ./thunderstorm-installer.sh

#. Read the list of changes. Then type ``y`` to start the installation.

The installer script does these steps:

#. It downloads THOR 11 with the signatures for the architecture of
   the system.
#. It installs THOR 11 and the license in ``/opt/nextron/thunderstorm``.
#. It writes the configuration file ``/etc/thunderstorm/thunderstorm.conf``.
#. It adds the user ``thunderstorm``. The service operates with this
   user.
#. It installs the update script ``/usr/local/sbin/thunderstorm-update``.
#. It adds and starts the service ``thor-thunderstorm``.

.. code-block:: console

   user@unix:~$ sudo ./thunderstorm-installer.sh
   ==============================================================
       ________                __            __
      /_  __/ /  __ _____  ___/ /__ _______ / /____  ______ _
       / / / _ \/ // / _ \/ _  / -_) __(_-</ __/ _ \/ __/  ' \
      /_/ /_//_/\_,_/_//_/\_,_/\__/_/ /___/\__/\___/_/ /_/_/_/
      v1.0.0

      THOR Thunderstorm Service Installer for THOR 11
   ==============================================================
   Started Thunderstorm Installer - version 1.0.0
   Writing log file to ./Thunderstorm_Installer_unix_20261209.log

   The script makes these changes to your system:
     1. Install THOR 11 into /opt/nextron/thunderstorm
     2. Write a configuration file to /etc/thunderstorm/thunderstorm.conf (if it does not exist)
     3. Add the user 'thunderstorm' for the service
     4. Add the service 'thor-thunderstorm'
     5. Install the update script /usr/local/sbin/thunderstorm-update

   To remove THOR Thunderstorm, enter: ./thunderstorm-installer.sh uninstall

   Do you want to install THOR Thunderstorm? (y/N) y
   Adding user 'thunderstorm' ...
   Downloading THOR 11 for Linux on x86_64 from update1.nextron-systems.com ...
   Installing the update script /usr/local/sbin/thunderstorm-update ...
   Adding the service thor-thunderstorm ...
   ==============================================================
   Finished THOR Thunderstorm Service Installer

   Service:          thor-thunderstorm (for example: systemctl status thor-thunderstorm)
   Configuration:    /etc/thunderstorm/thunderstorm.conf
   THOR and license: /opt/nextron/thunderstorm
   Upload and queue: /var/lib/thunderstorm
   Scan results:     /var/log/thunderstorm
   Service log:      journalctl -u thor-thunderstorm
   Update:           thunderstorm-update
   Uninstall:        ./thunderstorm-installer.sh uninstall

   Thunderstorm loads the signatures before it accepts samples. This can take some minutes.
   Then the status page is available on http://unix:8080/

When you start the installer script again, it installs the last THOR
11 version. It keeps these files:

* ``/etc/thunderstorm/thunderstorm.conf``
* The THOR configuration in ``/opt/nextron/thunderstorm/config``

Before the installation, the installer script shows a warning for
these conditions:

* ``/opt/nextron/thunderstorm`` contains THOR 11. The installer
  script replaces it with the last THOR 11 version.
* The service file ``/etc/systemd/system/thor-thunderstorm.service``
  contains changes. The installer script always writes a new service
  file. Thus, the changes are lost. Put your settings into
  ``/etc/thunderstorm/thunderstorm.conf``.
* ``/etc/thunderstorm/thunderstorm.conf`` does not contain the
  variable ``THUNDERSTORM_ARGS``.
* ``/etc/thunderstorm/thunderstorm.yml`` (THOR 10.7) is on the system.
* A different program uses the port of Thunderstorm.

Then you can stop the installation. With the parameter ``auto``, the
installer script shows the warnings and continues.

The log file of the installer script also contains information about
the system, for example the operating system and the IP addresses.
If you send the log file to our support, this information helps us.

Debugging
---------

Most Frequent Problems
^^^^^^^^^^^^^^^^^^^^^^

The License Is Not Correct
""""""""""""""""""""""""""

The service log shows a license error. Refer to
:ref:`usage/install-thunderstorm-service:examine the service log`.

Do these checks:

* The license type must be ``THOR Thunderstorm``.
* The host name in the license must be the host name of the system.
* The license must not be expired.

If a check fails, get a new license in the Customer Portal. Then
replace the license file. Refer to
:ref:`usage/maintenance:replace the license`.

A Different Program Uses the Port
"""""""""""""""""""""""""""""""""

The installer script shows a warning, and the service does not start.
The warning shows the program that uses the port. Do one of these
steps:

* Stop the program.
* Change the port of Thunderstorm with the flag ``--port`` in
  ``/etc/thunderstorm/thunderstorm.conf``. Then restart the service.
  Refer to :ref:`usage/maintenance:restart the service`.

Open the Status Page
^^^^^^^^^^^^^^^^^^^^

Thunderstorm accepts samples only after THOR loads the signatures.
This procedure can continue for some minutes. Then Thunderstorm shows
a status page on :samp:`http://127.0.0.1:8080/`.

The status page shows the number of scanned samples and the number of
samples in the queue. It also has a link to the API documentation.
You cannot scan files or examine scan results on the status page.

Examine the Service Log
^^^^^^^^^^^^^^^^^^^^^^^

The service log shows the messages of Thunderstorm and THOR, for
example license errors. To show the service log, enter:

.. code-block:: console

   user@unix:~$ sudo journalctl -u thor-thunderstorm -n 100

Start Thunderstorm Manually
^^^^^^^^^^^^^^^^^^^^^^^^^^^

To find a problem, you can stop the service and start Thunderstorm
in the terminal. Thunderstorm then shows all messages in the terminal.
These commands use the same flags as the service:

.. code-block:: console

   user@unix:~$ sudo systemctl stop thor-thunderstorm
   user@unix:~$ cd /opt/nextron/thunderstorm
   user@unix:/opt/nextron/thunderstorm$ sudo -u thunderstorm bash -c '. /etc/thunderstorm/thunderstorm.conf; ./tools/thunderstorm --thor-location . $THUNDERSTORM_ARGS -- $THOR_ARGS'

To stop Thunderstorm, press :kbd:`Ctrl+C`. Then start the service again:

.. code-block:: console

   user@unix:~$ sudo systemctl start thor-thunderstorm

Silent Installation
-------------------

To install without a confirmation prompt (for example, in an automated
installation), use the parameter ``auto``:

.. code-block:: console

   user@unix:~$ sudo ./thunderstorm-installer.sh auto

Uninstall Thunderstorm
----------------------

To remove THOR Thunderstorm, enter:

.. code-block:: console

   user@unix:~$ sudo ./thunderstorm-installer.sh uninstall

The uninstall function removes the service, the THOR installation, the
configuration, and the queue. It keeps these items:

* The user ``thunderstorm``
* The log files in ``/var/log/thunderstorm``

Install Thunderstorm for THOR 10.7
----------------------------------

THOR 10.7 has a different Thunderstorm service. The scripts for THOR
10.7 are in the ``thor10`` folder:

https://github.com/NextronSystems/nextron-helper-scripts/tree/master/thunderstorm/thor10

The THOR 10.7 installer script has the same file name as the THOR 11
installer script. Thus, these commands give it a different name:

.. code-block:: console

   user@unix:~$ wget -O thunderstorm-installer-thor10.sh https://raw.githubusercontent.com/NextronSystems/nextron-helper-scripts/master/thunderstorm/thor10/thunderstorm-installer.sh
   user@unix:~$ chmod +x thunderstorm-installer-thor10.sh
   user@unix:~$ sudo ./thunderstorm-installer-thor10.sh

For THOR 10.7, the service uses these paths:

.. list-table::
   :header-rows: 1
   :widths: 30, 70

   * - Component
     - Path
   * - Configuration
     - /etc/thunderstorm/thunderstorm.yml
   * - License
     - /etc/thunderstorm
   * - Binaries and Signatures
     - /opt/nextron/thunderstorm
   * - Logs
     - /var/log/thunderstorm
   * - Sample Files
     - /tmp/thunderstorm

The scripts for THOR 11 and the scripts for THOR 10.7 examine the THOR
version in ``/opt/nextron/thunderstorm``. If the version is not
correct, the script stops and shows the applicable script.

Change from THOR 10.7 to THOR 11
--------------------------------

THOR 11 does not use ``/etc/thunderstorm/thunderstorm.yml``. The
Thunderstorm flags in THOR 11 are different. Thus, the THOR 11
installer does not change a THOR 10.7 installation.

#. Make a copy of ``/etc/thunderstorm/thunderstorm.yml``.
#. Remove THOR 10.7 with the THOR 10.7 installer script. To download
   this script, refer to
   :ref:`usage/install-thunderstorm-service:install thunderstorm for thor 10.7`.

   .. code-block:: console

      user@unix:~$ sudo ./thunderstorm-installer-thor10.sh uninstall

#. Install THOR 11 with the THOR 11 installer script. Refer to
   :ref:`usage/install-thunderstorm-service:start thunderstorm installer script`.
#. Write your settings in ``/etc/thunderstorm/thunderstorm.conf``.
   Refer to :ref:`usage/next-steps:configuration`.

.. note::
   On THOR 10.7 installations from installer versions before 0.5.0,
   ``thunderstorm-update full`` can install THOR 11 in
   ``/opt/nextron/thunderstorm``. Then the THOR 10.7 service does not
   start. In this condition, start the THOR 11 installer script. It
   replaces the THOR 10.7 service.
