DAQ Test Playbook
=================

This playbook tells you how to prepare the EGSE Data Acquisition System (DAQ) for a test,
such as a cold flow, a static fire, or a launch. It also tells you how to find and fix common problems.

.. note::

   PDF copies of this playbook are also available, for printing. To get one, open the latest
   `Build PDFs run on main <https://github.com/waterloo-rocketry/docs/actions/workflows/build-pdfs.yml?query=branch%3Amain>`_,
   then download ``daq-test-playbook.pdf`` from the artifacts at the bottom of the run page.
   GitHub keeps artifacts for 90 days, and you must be signed in to GitHub to download them.

.. contents:: Table of Contents
   :depth: 2
   :local:

System Overview
---------------

EGSE is the ground support equipment box. It monitors sensor pressures and rocket telemetry.
The DAQ is the part of EGSE that reads the analog sensors. It has these parts:

* **Sensors**, such as pressure transducers (PTs), load cells, and thermocouples.
* **Patch panel boards**. Each sensor cable connects to a DAQ port on a patch panel board.
  The board sends the sensor signal to the LabJack.
* **LabJack T7**. It converts the analog signals into digital voltage readings.
* **Raspberry Pi** (the DAQ computer). It runs the Omnibus services in Docker containers.
  The services read the LabJack, convert voltages into units, log the data, and serve the DAQms dashboard.

Telemetry equipment is also in EGSE, but this playbook does not cover it.

.. graphviz::

   digraph daq_overview {
       rankdir=LR;
       node [shape=rectangle];
       Sensor -> "Patch panel port\n(Board B, Port P)" -> "LabJack T7\n(AIN channels)" -> "Raspberry Pi\n(Omnibus)" -> "DAQms in your browser\nhttp://daq.local:8080";
   }

Inside the Raspberry Pi, the data moves through these Omnibus services:

.. graphviz::

   digraph omnibus_services {
       rankdir=LR;
       node [shape=rectangle];
       "omnibus-source-ljm\n(reads LabJack, applies config.py)" -> "omnibus-server\n(message bus)";
       "omnibus-server\n(message bus)" -> "omnibus-globallog\n(writes log files)";
       "omnibus-server\n(message bus)" -> "omnibus-ws-server / omnibus-ws-bridge" -> "daqms\n(dashboard, port 8080)";
   }

The file ``config.py`` tells ``omnibus-source-ljm`` which sensor is on which LabJack channel,
and how to convert each voltage into a unit such as psi or kg.

Which Procedure to Use
----------------------

There are three procedures. Most tests need only the second and third.

.. graphviz::

   digraph procedures {
       rankdir=LR;
       node [shape=rectangle];
       Imaging [label="1. Raspberry Pi Imaging\n(only to fix a problem\nor to reimage the Pi)", style=dashed];
       Config [label="2. Sensor Configuration\n(every test, before test day)"];
       Checkout [label="3. Pre-Operation Checkout\n(every test, before operations)"];
       Imaging -> Config -> Checkout;
   }

.. list-table::
   :widths: 30 35 35
   :header-rows: 1

   * - Procedure
     - When to do it
     - Who can do it
   * - :doc:`raspberry-pi-imaging`
     - Only when the Raspberry Pi has a problem that a reboot does not fix, or when the team decides to reimage it.
     - A team member who knows Linux, SSH, Docker, and Ansible basics.
   * - :doc:`sensor-configuration`
     - Before test day, for every test, after the test's sensor list is known.
     - Any engineering team member who can type commands in a terminal and edit a text file.
   * - :doc:`pre-operation-checkout`
     - At every test, after sensor configuration and before operations start.
     - Any engineering team member who can type commands in a terminal.

Reference Pages
---------------

* :doc:`../sensor-calibrations` lists the slope, offset, and unit of all known sensors.
* `Appendix A: DAQ Towerside Software Configuration <https://docs.google.com/document/d/1-1sYyBhg22DjUSoIiEgljnt-mIqE6cLNasndFPfm0uM/edit?tab=t.knphgu7a080p>`_
  is the sign-off form for the Raspberry Pi imaging procedure.
* `EGSE Port Layout template sheet <https://docs.google.com/spreadsheets/d/1NUkzTGykBTY30KAmgvbSRYDP2Eel0eVXRuOBDazQT8o/edit?gid=0#gid=0>`_
  is the sensor sheet that you fill in for each test.

Addresses and Accounts
----------------------

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Item
     - Value
   * - SSH login
     - ``ssh daq@daq.local``. Ask the software or electrical leads for the password in the ``#software`` or ``#electrical`` Slack channel.
   * - DAQms dashboard
     - http://daq.local:8080
   * - code-server (file editor in your browser)
     - http://daq.local:9443
   * - DAQ computer wired IP address
     - ``192.168.0.100``
   * - WaterlooRocketry network router
     - ``192.168.0.1``

Procedures
----------

.. toctree::
   :maxdepth: 1

   raspberry-pi-imaging.rst
   sensor-configuration.rst
   pre-operation-checkout.rst
