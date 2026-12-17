Pre-Operation Checkout Procedure
================================

.. contents:: Table of Contents
   :depth: 2
   :local:

Scope of Procedure
------------------

This procedure makes sure that the DAQ is healthy before operations start. You do it at every test.
It checks that:

* The Raspberry Pi has enough free disk space.
* No Omnibus service is crashing.
* The running sensor configuration matches the port layout sheet.
* Every sensor reads.
* The jumpers on the patch panel boards match the AIN configuration in ``config.py``.
* The AIN configuration in ``config.py`` matches the configured hardware.
* Data is logged to disk.

This procedure follows the :doc:`sensor-configuration` procedure.
After this procedure, the DAQ is ready for operations.

Before you start, make sure that the system is in this state:

* The :doc:`sensor-configuration` procedure is complete.
* The printed port layout sheet is attached to the front of the EGSE panel.
* EGSE is powered on, and the WaterlooRocketry network is up.

.. graphviz::

   digraph checkout_flow {
       rankdir=LR;
       node [shape=rectangle];
       "Network\n(ping)" -> "Disk space\n(df)" -> "Services\n(docker ps)" -> "Sensor list\n(logs)" -> "Logging\n(data folder)" -> "Readings\n(DAQms)" -> "Jumpers and AIN\nconfig (panel)";
   }

Prerequisite Knowledge
----------------------

You do not need to know Linux, Docker, or Ansible. You must be able to do these tasks.
If you cannot, search online for the topic before you start.

* **Use a terminal.** On Windows, use PowerShell or Git Bash. On macOS, use Terminal. On Linux, use any terminal.
  Know how to type a command, press Enter, and read the output.
* **Use an SSH client.** Know how to log in with ``ssh daq@daq.local``. Windows 10 and later, macOS, and Linux include an SSH client.
  When you type a password in SSH, the terminal shows nothing. This is normal.
* **Use ping.** On macOS and Linux, use ``ping -c 5 daq.local``. On Windows, use ``ping -n 5 daq.local``.
* **Connect to a Wi-Fi network** and open a web page by its address, such as ``http://daq.local:8080``.
* **Read disk sizes**: ``G`` means gigabytes and ``M`` means megabytes.

Hardware Required
-----------------

None.

Tools Required
--------------

* ☐ 1 x Laptop with:

  * ☐ A terminal: PowerShell or Git Bash on Windows, Terminal on macOS or Linux
  * ☐ An SSH client
  * ☐ A web browser

* ☐ The DAQ password. Ask the software or electrical leads for the password in the ``#software`` or ``#electrical`` Slack channel.

Assembly Steps
--------------

Connect to the DAQ Computer
^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Connect the laptop to the WaterlooRocketry network.
2. Make sure that you are on the network: ``ping -c 5 192.168.0.1`` (on Windows: ``ping -n 5 192.168.0.1``).
   You must see replies and ``0.0% packet loss``.
3. Make sure that the DAQ computer is online: ``ping -c 5 daq.local`` (on Windows: ``ping -n 5 daq.local``).

   Example output:

   .. code-block:: text

      PING daq.local (192.168.0.100): 56 data bytes
      64 bytes from 192.168.0.100: icmp_seq=0 ttl=64 time=3.012 ms
      ...
      5 packets transmitted, 5 packets received, 0.0% packet loss

   If this fails and the Raspberry Pi has no status LEDs on, make sure that its USB-C power cable is connected.
   Then push the power button on the Raspberry Pi and wait 1 minute.

4. Log in: ``ssh daq@daq.local``. Type the DAQ password.

Check Disk Space
^^^^^^^^^^^^^^^^

5. Show the free disk space: ``df -h /``

   The ``Avail`` column must show **20G or more**.

   .. code-block:: text

      Filesystem      Size  Used Avail Use% Mounted on
      /dev/mmcblk0p2   58G   11G   45G  20% /

   If less than 20 GB is free, stop and ask the software leads for help in the ``#software`` Slack channel. Do not delete files yourself.

Check the Services
^^^^^^^^^^^^^^^^^^

6. Show the status of all services:

   .. code-block:: bash

      docker ps -a --format "table {{.Names}}\t{{.Status}}"

   Example output:

   .. code-block:: text

      NAMES                                     STATUS
      omnibus-deploy-daqms-1                    Up 3 hours
      omnibus-deploy-omnibus-ws-bridge-1        Up 3 hours
      omnibus-deploy-omnibus-source-ljm-1       Up 25 minutes
      omnibus-deploy-omnibus-globallog-1        Up 3 hours
      omnibus-deploy-omnibus-ws-server-1        Up 3 hours
      omnibus-deploy-parsley-source-injector-1  Up 3 hours
      omnibus-deploy-parsley-source-upper-1     Up 3 hours
      omnibus-deploy-omnibus-server-1           Up 3 hours
      code-server                               Up 3 hours

7. Make sure that each of these services shows ``Up`` for 1 minute or more.
   In the output, each name has ``omnibus-deploy-`` before it and ``-1`` after it.

   * ☐ ``omnibus-server``
   * ☐ ``omnibus-source-ljm``
   * ☐ ``omnibus-globallog``
   * ☐ ``omnibus-ws-server``
   * ☐ ``omnibus-ws-bridge``
   * ☐ ``daqms``

   A service is **crash looping** if its status shows ``Restarting``, or shows ``Up`` for only a few seconds.
   To confirm, wait 1 minute and do step 6 again. A healthy service shows a longer ``Up`` time. A crash looping service does not.

   .. code-block:: text

      omnibus-deploy-omnibus-source-ljm-1       Restarting (1) 4 seconds ago     ◄── crash looping

   * If ``omnibus-source-ljm`` is crash looping, do steps 8 to 16 of :doc:`sensor-configuration` to find and fix the error.
   * If a different service is crash looping, stop and ask the software leads for help in the ``#software`` Slack channel.

   The ``parsley-source-*`` services are for telemetry. This playbook does not cover them.

Check the Running Sensor Configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

8. Go to the deployment folder: ``cd ~/omnibus-deploy``
9. Show the sensor list that the LabJack service loaded when it started last:

   .. code-block:: bash

      docker compose logs omnibus-source-ljm | grep -A 40 "Sensors:" | tail -n 40

   Example output:

   .. code-block:: text

      omnibus-source-ljm-1  | Sensors:
      omnibus-source-ljm-1  |   [NPT-201] N2 Fill (psi) on AIN86
      omnibus-source-ljm-1  |   [NPT-202] Pneumatics (psi) on AIN94
      omnibus-source-ljm-1  |   [OPT-301] Ox Tank (psi) on AIN70
      omnibus-source-ljm-1  | Opened a LabJack with Device type: 7, ...
      ...
      omnibus-source-ljm-1  | Stream started with a scan rate of 1000.0 Hz

10. Compare the last ``Sensors:`` list in the output with the printed port layout sheet on the EGSE panel.
    Make sure that each sensor has the correct name and AIN channel.
    If they do not agree, do the :doc:`sensor-configuration` procedure again.

Check Data Logging
^^^^^^^^^^^^^^^^^^

``omnibus-globallog`` writes all data to a log file in ``~/omnibus-deploy/data``. It starts a new file each time the service starts.

11. Show the newest log files: ``ls -lt ~/omnibus-deploy/data | head -n 3``

    Example output:

    .. code-block:: text

       total 734512
       -rw-r--r-- 1 root root 41838592 Jul 26 14:02 2026_07_26-11_15_07_AM.log
       -rw-r--r-- 1 root root 96714752 Jul 25 17:40 2026_07_25-09_02_44_AM.log

12. Wait 10 seconds. Do step 11 again. The size (the number before the date) of the newest file must be larger.
    If it does not increase, stop and ask the software leads for help in the ``#software`` Slack channel. Data is not being logged.

13. Type ``exit`` to close the SSH session.

Check the Readings
^^^^^^^^^^^^^^^^^^

14. In a web browser, go to http://daq.local:8080 (DAQms).
15. Make sure that DAQms connects, and that every sensor on the port layout sheet is available.
16. For each sensor, make sure that the reading changes over time (it is live) and is plausible.
    For example, a PT that is open to the atmosphere reads near 0 psi.

    .. tip::

       A 4-20 mA sensor that reads exactly its calibration offset, such as ``-362.5 psi`` for an IFM PT5402,
       sees 0 mA. Thus the sensor is disconnected, the port is not configured, or the channel in ``config.py`` is wrong.

Check the Patch Panel Hardware
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Look at the patch panel boards on EGSE. Use the printed port layout sheet and the ``Sensors:`` list from step 9.
The **Sensor Types** table in the sheet shows the jumper position (**Pin 3 Jumper**) for each sensor type.

17. For each port that you use, make sure that the jumpers on its patch panel board match the AIN configuration in ``config.py``.
    The port type decides the jumpers (see "Port Types" in :doc:`sensor-configuration`):

    * A two 4-20 mA port must have the 4-20 mA jumper position, and its sensors must use the AIN+ and AIN- channels with ``Connection.SINGLE``.
    * A differential port must have the differential jumper position, and its sensor must use the AIN+ channel with ``Connection.DIFFERENTIAL``.
    * A single-ended port must have the single-ended jumper position, and its sensor must use the AIN+ channel with ``Connection.SINGLE``.

18. For each sensor in the ``Sensors:`` list, make sure that the AIN channel in ``config.py`` matches the hardware.
    The board and port that the sensor cable is connected to must give that AIN channel
    (see the DAQ port to LabJack channel map in :doc:`sensor-configuration`),
    and the sensor type on the port must be the sensor type that ``config.py`` expects.

If a jumper or an AIN channel does not match, stop. Fix the jumper or the cable, or do the
:doc:`sensor-configuration` procedure again. Then do the steps of this procedure again.
