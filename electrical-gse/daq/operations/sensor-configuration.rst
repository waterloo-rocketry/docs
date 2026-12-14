Sensor Configuration Procedure
==============================

.. contents:: Table of Contents
   :depth: 2
   :local:

Scope of Procedure
------------------

This procedure sets up the DAQ for the sensors of one test. Do it for every test, **before test day**.
In this procedure, you:

1. Fill in the EGSE port layout sheet for the test.
2. Configure the patch panel ports for the sensors.
3. Change ``config.py`` on the Raspberry Pi to match the sheet.
4. Make sure that each sensor reads correctly.

.. graphviz::

   digraph sensor_config_flow {
       rankdir=LR;
       node [shape=rectangle];
       "Fill in the\nport layout sheet" -> "Configure the\npatch panel ports" -> "Edit config.py\nin code-server" -> "Restart\nomnibus-source-ljm" -> "Check readings\nin DAQms" -> "Print the sheet and\nattach it to EGSE";
   }

This procedure follows the :doc:`raspberry-pi-imaging` procedure, if that procedure was necessary.
After this procedure, do the :doc:`pre-operation-checkout` procedure.

Before you start, make sure that the system is in this state:

* The Raspberry Pi software is deployed (see :doc:`raspberry-pi-imaging`). You do not need to deploy it again for each test.
* EGSE is powered on, and the WaterlooRocketry network is up.
* You know which sensors the test uses.
* The sensors are connected to the DAQ ports, or you are ready to connect them.

Prerequisite Knowledge
----------------------

You do not need to know Linux, Docker, or Ansible. You must be able to do these tasks.
If you cannot, search online for the topic before you start.

* **Use a terminal.** On Windows, use PowerShell or Git Bash. On macOS, use Terminal. On Linux, use any terminal.
  Know how to type a command, press Enter, and copy text from the output.
* **Use an SSH client.** Know how to log in with ``ssh daq@daq.local``. Windows 10 and later, macOS, and Linux include an SSH client.
  When you type a password in SSH, the terminal shows nothing. This is normal.
* **Use ping.** ``ping`` checks that a computer is on the network. On macOS and Linux, use ``ping -c 5 daq.local``.
  On Windows, use ``ping -n 5 daq.local``.
* **Connect to a Wi-Fi network** and open a web page by its address, such as ``http://daq.local:8080``.
* **Read and edit simple Python.** ``config.py`` is a Python file. Know these rules:

  * A line that starts with ``#`` is a comment. Python ignores it.
  * Indentation (the spaces at the start of a line) is important. Each ``Sensor(...)`` line in ``setup()`` must start with the same number of spaces.
  * Text in quotes, such as ``"AIN86"``, is a string. Keep the quotes.
  * Each opening bracket ``(`` must have a closing bracket ``)``.

* **Use Google Sheets**: make a copy of a sheet, edit it, and print it.
* **Understand sensor outputs** at a basic level: a 4-20 mA current output, a 0-5 V voltage output,
  and a bridge (mV/V) output, such as from a load cell.

Hardware Required
-----------------

* ☐ The sensors for the test, with their cables
* ☐ 1 x Water-resistant sleeve, to hold the printed port layout sheet

Tools Required
--------------

* ☐ 1 x Laptop with:

  * ☐ A terminal: PowerShell or Git Bash on Windows, Terminal on macOS or Linux
  * ☐ An SSH client
  * ☐ A web browser
  * ☐ Access to the `EGSE Port Layout template sheet <https://docs.google.com/spreadsheets/d/1NUkzTGykBTY30KAmgvbSRYDP2Eel0eVXRuOBDazQT8o/edit?gid=0#gid=0>`_

* ☐ 1 x Printer
* ☐ The DAQ password. Ask the software or electrical leads for the password in the ``#software`` or ``#electrical`` Slack channel.

Background: DAQ Ports and AIN Channels
--------------------------------------

Read this section before the assembly steps. It explains how a physical DAQ port connects to a name in ``config.py``.

Port Names
^^^^^^^^^^

EGSE has 5 patch panel boards. Each board has 3 ports. "B1 P2" means board 1, port 2.

Each port connects to **two** LabJack channels: a positive channel (AIN+) and a negative channel (AIN-).
``config.py`` uses the logical AIN name, such as ``"AIN86"``.

.. list-table:: DAQ port to LabJack channel map
   :widths: 10 10 20 20 20 20
   :header-rows: 1

   * - Board
     - Port
     - Logical AIN+
     - Logical AIN-
     - Physical AIN+ terminal
     - Physical AIN- terminal
   * - 1
     - 1
     - ``AIN87``
     - ``AIN95``
     - X4:DAC1
     - X4:FIO7
   * - 1
     - 2
     - ``AIN86``
     - ``AIN94``
     - X4:DAC0
     - X4:FIO6
   * - 1
     - 3
     - ``AIN85``
     - ``AIN93``
     - X4:AIN13
     - X4:FIO5
   * - 2
     - 1
     - ``AIN84``
     - ``AIN92``
     - X4:AIN12
     - X4:FIO4
   * - 2
     - 2
     - ``AIN83``
     - ``AIN91``
     - X4:AIN11
     - X4:FIO3
   * - 2
     - 3
     - ``AIN82``
     - ``AIN90``
     - X4:AIN10
     - X4:FIO2
   * - 3
     - 1
     - ``AIN81``
     - ``AIN89``
     - X4:AIN9
     - X4:FIO1
   * - 3
     - 2
     - ``AIN80``
     - ``AIN88``
     - X4:AIN8
     - X4:FIO0
   * - 3
     - 3
     - ``AIN71``
     - ``AIN79``
     - X3:FIO7
     - X4:AIN7
   * - 4
     - 1
     - ``AIN70``
     - ``AIN78``
     - X3:FIO6
     - X4:AIN6
   * - 4
     - 2
     - ``AIN69``
     - ``AIN77``
     - X3:FIO5
     - X4:AIN5
   * - 4
     - 3
     - ``AIN68``
     - ``AIN76``
     - X3:FIO4
     - X4:AIN4
   * - 5
     - 1
     - ``AIN67``
     - ``AIN75``
     - X3:FIO3
     - X4:AIN3
   * - 5
     - 2
     - ``AIN66``
     - ``AIN74``
     - X3:FIO2
     - X4:AIN2
   * - 5
     - 3
     - ``AIN65``
     - ``AIN73``
     - X3:FIO1
     - X4:AIN1

You use only the logical AIN columns in ``config.py``. The physical terminal columns show where
each channel is wired. They help when you debug the wiring.

Port Types
^^^^^^^^^^

You can configure each port for **one** of three types. The port type decides how many sensors the port reads,
and which AIN channels you put in ``config.py``.

.. code-block:: text

   One DAQ port (example: B1 P2)          LabJack channels
   ─────────────────────────────          ────────────────
   Single-ended voltage:
     sensor signal ───────────────────►   AIN86 (AIN+), measured against ground

   Differential voltage:
     sensor + ────────────────────────►   AIN86 (AIN+) ┐ measured as
     sensor − ────────────────────────►   AIN94 (AIN-) ┘ AIN+ minus AIN-

   Two 4-20 mA current sensors:
     sensor A (Tag+) ─► 100 Ω resistor ─► AIN86 (AIN+), voltage against ground
     sensor B (Tag-) ─► 100 Ω resistor ─► AIN94 (AIN-), voltage against ground

The patch panel board converts each 4-20 mA current into a voltage with a 100 Ω resistor.
Thus the LabJack reads 0.4 V to 2.0 V for 4 mA to 20 mA.

.. list-table:: How to configure each port type in ``config.py``
   :widths: 20 20 20 40
   :header-rows: 1

   * - Port type
     - Typical sensors
     - Sensor lines
     - What to write
   * - Single-ended voltage
     - Anemometer, hall sensor, 0-10 V transducer
     - 1
     - Use the **AIN+** channel and ``Connection.SINGLE``. Do not use the AIN- channel.
   * - Differential voltage
     - Load cells, strain gauges, Kulite PTs
     - 1
     - Use the **AIN+** channel and ``Connection.DIFFERENTIAL``. The software finds the matching AIN- channel automatically.
       Do not write a second sensor on the AIN- channel.
   * - Two 4-20 mA current sensors
     - IFM and TDL / TDM PTs, Promass flowmeter
     - 1 or 2
     - Write the Tag+ sensor on the **AIN+** channel and the Tag- sensor on the **AIN-** channel.
       Use ``Connection.SINGLE`` and an input range of ``10`` for both.

The Sensor Line
^^^^^^^^^^^^^^^

Each sensor is one ``Sensor(...)`` line in the ``setup()`` function of ``config.py``:

.. code-block:: python

   Sensor("NAME", "CHANNEL", RANGE, CONNECTION,
          CALIBRATION)

Replace each placeholder:

* ``NAME``: the sensor name, shown in DAQms. Each name must be unique. Use the tag and description from the port layout sheet, for example ``"[NPT-201] N2 Fill"``.
  The software adds the unit after the name, for example ``[NPT-201] N2 Fill (psi)``. Do not type the unit in the name.
* ``CHANNEL``: the logical AIN channel from the port map, with quotes.
* ``RANGE``: the input range in volts. The LabJack accepts only ``10``, ``1``, ``0.1``, or ``0.01``.
  Use the smallest range that is larger than the highest voltage the sensor can output.
  For example, use ``10`` for 4-20 mA sensors (up to 2.0 V) and 0-5 V sensors, and ``0.1`` for a load cell with an output below 100 mV.
* ``CONNECTION``: ``Connection.SINGLE`` or ``Connection.DIFFERENTIAL``, from the port type table.
* ``CALIBRATION``: copy it from :doc:`../sensor-calibrations`. It converts volts into units.

For example, this line is an IFM PT5402 pressure transducer (4-20 mA, 0-1450 psi) on the AIN+ channel of B1 P2:

.. code-block:: python

   Sensor("[NPT-201] N2 Fill", "AIN86", 10, Connection.SINGLE,
          LinearCalibration(1/100*1450/0.016, -0.004*1450/0.016, "psi"))

* Name: ``"[NPT-201] N2 Fill"``. DAQms shows ``[NPT-201] N2 Fill (psi)``.
* Channel: ``"AIN86"``, the AIN+ channel of B1 P2.
* Input range: ``10``, because the sensor outputs up to 2.0 V.
* Connection: ``Connection.SINGLE``, because B1 P2 is a 4-20 mA port.
* Calibration: the IFM PT5402 row of :doc:`../sensor-calibrations`.

Do not change ``SCANS_PER_READ`` or ``SCAN_RATE`` at the top of the file. Change ``SCAN_RATE`` only to fix a
``STREAM_SCAN_OVERLAP`` error (see `Troubleshooting`_).

Here is a complete example. It uses B1 P2 for two 4-20 mA PTs and B4 P1 for a differential Kulite PT:

.. code-block:: python

   def setup():
       """
       Setup the sensors.
       """

       # B1 P2 - two 4-20 mA sensors
       # IFM PT 5402: 4-20mA 0-1450 psi
       Sensor("[NPT-201] N2 Fill", "AIN86", 10, Connection.SINGLE,
              LinearCalibration(1/100*1450/0.016, -0.004*1450/0.016, "psi"))
       # IFM PT 2402: 4-20mA 0-1000 psi
       Sensor("[NPT-202] Pneumatics", "AIN94", 10, Connection.SINGLE,
              LinearCalibration(1/100*1000/0.016, -0.004*1000/0.016, "psi"))

       # B4 P1 - differential
       # Kulite ETM-375-70BARSG: 0-70 bar, 0-5 V
       Sensor("[OPT-301] Ox Tank", "AIN70", 10, Connection.DIFFERENTIAL,
              LinearCalibration(70/5 * 14.5038, 0, "psi"))

Assembly Steps
--------------

Fill In the Port Layout Sheet
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Open the `EGSE Port Layout template sheet <https://docs.google.com/spreadsheets/d/1NUkzTGykBTY30KAmgvbSRYDP2Eel0eVXRuOBDazQT8o/edit?gid=0#gid=0>`_.
   Select **File** > **Make a copy**. Give the copy the name and date of the test.
2. For each sensor, select a board and port. Use the port type that the sensor needs (see `Port Types`_).
3. In the row for that board and port, fill in:

   * **Tag+**: the sensor on the AIN+ channel.
   * **Tag-**: the second 4-20 mA sensor on the AIN- channel, if there is one. Leave it empty for other port types.
   * **Sensor Type**: a type from the **Sensor Types** table at the bottom of the sheet.

   Example rows:

   .. code-block:: text

      Board  Port  Tag+                 Logical AIN+  Tag-                   Logical AIN-  Sensor Type
      1      2     [NPT-201] N2 Fill    86            [NPT-202] Pneumatics   94            IFM PT
      4      1     [OPT-301] Ox Tank    70                                   78            Kulite PT

Configure the Patch Panel Ports
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

4. Configure each port that you use for its sensor type. Use the **Excitation**, **Reading Mode**, and **Pin 3 Jumper**
   columns of the **Sensor Types** table in the sheet. If you do not know how to configure a port, ask the electrical leads for help in the ``#electrical`` Slack channel.
5. Connect each sensor to the port in the sheet.

Edit config.py
^^^^^^^^^^^^^^

6. Connect the laptop to the WaterlooRocketry network.
7. Make sure that the DAQ computer is online: ``ping -c 5 daq.local`` (on Windows: ``ping -n 5 daq.local``).

   Example output:

   .. code-block:: text

      PING daq.local (192.168.0.100): 56 data bytes
      64 bytes from 192.168.0.100: icmp_seq=0 ttl=64 time=3.012 ms
      ...
      5 packets transmitted, 5 packets received, 0.0% packet loss

   If you see ``Request timeout``, ``cannot resolve daq.local``, or ``100.0% packet loss``, do these checks:

   * Make sure that the laptop is on the WaterlooRocketry network.
   * Make sure that the Raspberry Pi has status LEDs on. If no LEDs are on, make sure that its USB-C power cable is connected,
     then push the power button on the Raspberry Pi.

8. In a web browser, go to http://daq.local:9443. This opens code-server, a text editor that runs on the Raspberry Pi.
   code-server opens the ``omnibus-deploy`` folder.

   If the browser shows a warning about the TLS certificate, dismiss it. For example, click **Advanced**,
   then **Proceed to daq.local**. Dismiss the warning only for ``daq.local``.
9. In the file explorer on the left, open ``config`` > ``config.py``.

   .. code-block:: text

      OMNIBUS-DEPLOY
      ├── config
      │   ├── config.py           ◄── edit this file
      │   └── config.py.example   (reference only, do not edit)
      ├── data                    (log files)
      └── docker-compose.yml      (do not edit)

10. In the ``setup()`` function, make one ``Sensor(...)`` line for each row of the sheet:

    * A port with one sensor has one line on the AIN+ channel.
    * A port with two 4-20 mA sensors has two lines: one on AIN+ and one on AIN-.
    * Copy the calibration for each sensor from :doc:`../sensor-calibrations`.
    * Put a ``#`` at the start of each line for a sensor that the test does not use, or delete the line.
    * Add a comment with the board and port above each sensor, for example ``# B1 P2``.

11. Save the file: press **Ctrl+S** (Windows and Linux) or **Cmd+S** (macOS).

.. note::

   code-server cannot run Docker commands. Its built-in terminal runs inside the code-server container, not on the Raspberry Pi.
   Use SSH from your laptop's terminal for all commands in this procedure.

Apply and Check the Configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The LabJack service reads ``config.py`` only when it starts. Restart it to use your changes.

12. In your laptop's terminal, log in to the Raspberry Pi: ``ssh daq@daq.local``. Type the DAQ password.
    If SSH asks ``Are you sure you want to continue connecting (yes/no/[fingerprint])?``, type ``yes``.
13. Go to the deployment folder: ``cd ~/omnibus-deploy``
14. Restart the LabJack service: ``docker compose restart omnibus-source-ljm``

    Example output:

    .. code-block:: text

       [+] Restarting 1/1
        ✔ Container omnibus-deploy-omnibus-source-ljm-1  Started

15. Wait 10 seconds. Then show the service log: ``docker compose logs --since 1m omnibus-source-ljm``

    Make sure that the ``Sensors:`` list has each sensor on the correct channel,
    and that a line starts with ``Stream started``. Example output:

    .. code-block:: text

       omnibus-source-ljm-1  | Omnibus Server: localhost
       omnibus-source-ljm-1  | Sensors:
       omnibus-source-ljm-1  |   [NPT-201] N2 Fill (psi) on AIN86
       omnibus-source-ljm-1  |   [NPT-202] Pneumatics (psi) on AIN94
       omnibus-source-ljm-1  |   [OPT-301] Ox Tank (psi) on AIN70
       omnibus-source-ljm-1  | Opened a LabJack with Device type: 7, Connection type: ...,
       omnibus-source-ljm-1  | Serial number: ..., IP address: ..., Port: ...,
       omnibus-source-ljm-1  | Max bytes per MB: ...
       omnibus-source-ljm-1  | Number of addresses set up: 3
       omnibus-source-ljm-1  | Scan list names: ['AIN86', 'AIN94', 'AIN70']
       omnibus-source-ljm-1  | Stream started with a scan rate of 1000.0 Hz

    If you see an error, find it in `Troubleshooting`_. Fix ``config.py``, then do steps 14 and 15 again.

16. Wait 1 minute. Then make sure that the service did not restart:

    .. code-block:: bash

       docker compose ps -a --format "table {{.Service}}\t{{.Status}}" omnibus-source-ljm

    The ``STATUS`` column must show ``Up`` for 1 minute or more. If it shows ``Restarting``, or ``Up`` for only a few seconds,
    the service is crashing. Do step 15 again to see the error.

    .. code-block:: text

       SERVICE              STATUS
       omnibus-source-ljm   Up 2 minutes

17. Type ``exit`` to close the SSH session.
18. In a web browser, go to http://daq.local:8080 (DAQms). Add a plot for each sensor.
19. For each sensor, make sure that the reading is plausible. For example, a PT that is open to the atmosphere reads near 0 psi.

    .. tip::

       A 4-20 mA sensor that reads exactly its calibration offset, such as ``-362.5 psi`` for an IFM PT5402,
       sees 0 mA. Thus the sensor is disconnected, the port is not configured, or the channel in ``config.py`` is wrong.

Record the Configuration
^^^^^^^^^^^^^^^^^^^^^^^^

20. **Make sure that the sheet and** ``config.py`` **agree: the same sensors, on the same channels.**
21. Print the port layout sheet. **Write your initials on it.**
22. Put the printed sheet in a water-resistant sleeve. **Attach it to the front of the EGSE panel.**

Save the Configuration for Later Use
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Do this step if the next test can use the same sensors. You then do not need to write ``config.py`` again.

23. In your laptop's terminal, log in to the Raspberry Pi (``ssh daq@daq.local``) and go to the configuration folder:
    ``cd ~/omnibus-deploy/config``. Copy ``config.py`` to a new file with the name of the test:

    .. code-block:: bash

       cp config.py config-cold-flow-1.py

    Then type ``exit`` to close the SSH session.

To use a saved configuration, log in again, go to the same folder, and copy the saved file over ``config.py``:
``cp config-cold-flow-1.py config.py``. Then do steps 14 and 15 to restart the LabJack service and check the log.

Troubleshooting
---------------

Find the message from step 15 in this table.

.. list-table::
   :widths: 40 30 30
   :header-rows: 1

   * - Log message
     - Cause
     - Fix
   * - ``Error: Duplicate sensors named [NPT-201] N2 Fill.``
     - Two ``Sensor`` lines have the same name.
     - Give each sensor a unique name.
   * - ``ValueError: Invalid input range 0.2 for sensor ... Must be 10, 1, 0.1, or 0.01.``
     - The input range is not a LabJack range. Old NI configurations used ``0.2``, ``2``, and ``5``.
     - Use ``10``, ``1``, ``0.1``, or ``0.01``.
   * - ``ValueError: AIN94 does not have a valid negative channel.``
     - A ``Connection.DIFFERENTIAL`` sensor uses an AIN- channel, or a channel that is not in the port map.
     - Use the AIN+ channel of the port.
   * - ``SyntaxError``, ``NameError``, or ``IndentationError``, with ``File ".../config.py", line N``
     - ``config.py`` has a typing error on line N. For example, a missing bracket, quote, or comma.
     - Correct line N. Compare it with the examples on this page.
   * - ``Error handling LabJack device: LJM library error code 2942 STREAM_SCAN_OVERLAP``
     - The sampling rate is too high. The LabJack started a new scan before it finished reading all channels of the last scan.
       LabJack says that this error generally occurs when ``SCAN_RATE`` is more than the maximum sample rate divided by the number of channels.
       Thus more sensors make this error more likely. Small input ranges (``0.1`` and ``0.01``) also lower the maximum sample rate.
       See error 2942 in LabJack's `error list <https://github.com/labjack/ljm_constants/blob/master/LabJack/LJM/ljm_constants.json>`_.
     - Lower ``SCAN_RATE`` at the top of ``config.py``. For example, change ``SCAN_RATE = 1000`` to ``SCAN_RATE = 500``.
       Then restart the service (steps 14 and 15). If the error stays, lower ``SCAN_RATE`` again.
   * - A LabJack device error that says ``Stream already started``
     - The LabJack is still running a stream from an earlier start of the service.
     - Unplug the LabJack, then plug it in again. Then restart the service (steps 14 and 15).
   * - ``Error handling LabJack device: LJM library error code ... LJME_...``
     - The service cannot open the LabJack.
     - Make sure that the LabJack is powered on and connected. Then ask the electrical leads for help in the ``#electrical`` Slack channel.
   * - No error, but a sensor reads a constant or wrong value
     - Wrong channel, wrong port type, wrong calibration, or a wiring problem.
     - Compare the sheet, the port configuration, and ``config.py``. Check the cable.
