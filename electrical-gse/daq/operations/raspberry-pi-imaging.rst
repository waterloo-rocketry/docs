Raspberry Pi Imaging Procedure
==============================

.. contents:: Table of Contents
   :depth: 2
   :local:

Scope of Procedure
------------------

This procedure installs a new operating system and the Omnibus software on the DAQ Raspberry Pi.
It also makes a backup copy of the finished microSD card.

Do this procedure only when one of these conditions is true:

* The Raspberry Pi has a problem that a reboot does not fix.
* The team decides to reimage the Raspberry Pi, for example before a launch campaign.

After this procedure, do the :doc:`sensor-configuration` procedure.

Before you start, make sure that the system is in this state:

* EGSE is powered on with wall power.
* The WaterlooRocketry network is up and healthy.
* The DAQ Raspberry Pi hardware is known to work.
* The ``UniversityOfWaterloo`` Wi-Fi network, or a different Wi-Fi network with internet access, is available.
* You have a GitHub account in the ``waterloo-rocketry`` GitHub organization.
* The ``daq-raspi-deploy`` folder of the ``universe`` repository has the correct configuration for the test or launch.

The procedure has three stages:

.. graphviz::

   digraph imaging_stages {
       rankdir=LR;
       node [shape=rectangle];
       "Flash two microSD cards\n(steps 1-15)" -> "Boot SD 1 and run Ansible\n(steps 16-31)" -> "Back up SD 1 to SD 2\n(steps 32-47)";
   }

Prerequisite Knowledge
----------------------

Learn the basics of these tools before you start. This procedure does not explain them.

* **Terminal and shell**: how to open a terminal, change folders with ``cd``, and run commands.
  On Windows, use Git Bash for all commands in this procedure.
* **SSH**: how to log in to a remote computer with ``ssh user@host``, and what a host key warning means.
* **Linux command line**: ``sudo``, ``ls``, ``cp``, and how to edit a file with ``nano``.
* **NetworkManager (nmcli)**: how to connect a Linux computer to a Wi-Fi network.
* **Ansible**: what a playbook and an inventory are, and how to read the ``PLAY RECAP`` at the end of a run.
  See the `Ansible getting started guide <https://docs.ansible.com/ansible/latest/getting_started/index.html>`_.
* **uv**: how ``uv sync`` and ``uv run`` install and run a Python project.
  See the `uv documentation <https://docs.astral.sh/uv/>`_.
* **Docker and Docker Compose**: what a container is, and how to read ``docker ps``.
  See the `Docker Compose documentation <https://docs.docker.com/compose/>`_.
* **Disk devices**: how to find the device name of a microSD card on your platform.
  ``dd`` writes to the device that you give it. If you give the wrong device, you can erase your own computer's disk.

Hardware Required
-----------------

* ☐ 2 x Raspberry Pi boot microSD cards, 32 GB or larger. Each card must be rated Class 10, A2 (A1 is acceptable if necessary), and U3 / V30.
* ☐ 1 x Organization bin, labeled "SOFTWARE"

Tools Required
--------------

* ☐ 1 x Provisioning computer. This is the personal laptop of a team member.
  It must have 10 GB or more of free space on the main drive after you install the software below.

  * ☐ macOS, a common Linux distribution with systemd, or Windows with Git Bash
  * ☐ An SSH client
  * ☐ `Raspberry Pi Imager <https://www.raspberrypi.com/software/>`_
  * ☐ Git
  * ☐ `uv <https://docs.astral.sh/uv/getting-started/installation/>`_. uv installs Python 3.13 for the project if it is not already installed.
  * ☐ ``gzip``
  * ☐ On Windows only: `dd for Windows <http://www.chrysocome.net/dd>`_
  * ☐ The Raspberry Pi OS Lite image, 2026-06-18:
    `2026-06-18-raspios-trixie-arm64-lite.img.xz <https://downloads.raspberrypi.com/raspios_lite_arm64/images/raspios_lite_arm64-2026-06-19/2026-06-18-raspios-trixie-arm64-lite.img.xz>`_.
    Its SHA256 hash is ``acff736ca7945e3b305f07cda4abdb870910e12634991da69783611756e381b3``.
  * ☐ A clone of the `universe repository <https://github.com/waterloo-rocketry/universe>`_ on the latest ``main``.
    7-digit short commit hash: ______________ (write in pen)

* ☐ 1 x microSD card reader
* ☐ 1 x USB hub, if necessary
* ☐ 1 x USB or USB-C to Ethernet adapter, if necessary
* ☐ 1 x Ethernet cable, RJ45 to RJ45

Assembly Steps
--------------

.. note::

   On Windows, run all commands in Git Bash. On Windows, ``ping`` uses ``-n`` instead of ``-c``.
   For example, use ``ping -n 5 daq.local``.

Flash the microSD Cards
^^^^^^^^^^^^^^^^^^^^^^^

1. Open a terminal in the folder that contains the Raspberry Pi OS Lite image.
2. Calculate the SHA256 hash of the image:

   * Linux and Git Bash: ``sha256sum 2026-06-18-raspios-trixie-arm64-lite.img.xz``
   * macOS: ``shasum -a 256 2026-06-18-raspios-trixie-arm64-lite.img.xz``

   Example output:

   .. code-block:: text

      acff736ca7945e3b305f07cda4abdb870910e12634991da69783611756e381b3  2026-06-18-raspios-trixie-arm64-lite.img.xz

3. Make sure that the hash is the same as the hash in `Tools Required`_. If it is different, download the image again.
4. Go to the ``areas/infra/daq-raspi-deploy`` folder in your clone of ``universe``, and update it:

   .. code-block:: bash

      cd <path-to-universe>/areas/infra/daq-raspi-deploy
      git checkout main && git pull

5. Install Ansible and the other dependencies: ``uv sync --locked``
6. Install the Ansible collections: ``uv run ansible-galaxy collection install -r requirements.yml``
7. Identify the two microSD cards. The **smaller** card is "DAQ PC SD 1". The other card is "DAQ PC SD 2".
8. Put DAQ PC SD 1 into the provisioning computer. Use an adapter if necessary.
9. Open Raspberry Pi Imager.
10. On the device page, select **Raspberry Pi 5**, then select **Next**.
11. On the OS page, select **Use Custom**. Select ``2026-06-18-raspios-trixie-arm64-lite.img.xz``.
12. On the storage page, select the microSD card. **Make sure that it is the correct device.**
13. Accept the warnings and write the image. Wait until the write is complete.
    Do not eject or remove the microSD card.
14. Copy all the files in the ``cloud-init/`` folder of ``daq-raspi-deploy`` to the root of the microSD card's boot partition.
    Replace the files that are already there.

    The boot partition is the only partition that Windows and macOS show.
    It is formatted as FAT32 and is smaller than 1 GB.

    .. code-block:: text

      daq-raspi-deploy/cloud-init/          microSD boot partition (FAT32, < 1 GB)
      ├── meta-data          ──copy──►      ├── meta-data
      ├── network-config     ──copy──►      ├── network-config
      └── user-data          ──copy──►      ├── user-data
                                            └── (other boot files, do not change)

15. Safely eject the microSD card. Label it "DAQ PC SD 1".
    Then do steps 8 to 14 again with the second card. Eject it, and label it "DAQ PC SD 2".

Boot the Raspberry Pi and Deploy the Software
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

16. Disconnect the Raspberry Pi USB-C power cable, if it is connected.
17. Apply power to EGSE. Wait approximately 3 to 5 minutes.
18. Put DAQ PC SD 1 into the microSD card slot at the back of the Raspberry Pi. **Do not force the card in.**
19. Connect the provisioning computer with Ethernet to any port on the EGSE network equipment that is **not** labeled WAN.

    .. code-block:: text

      Provisioning computer ──Ethernet──► EGSE network switch (not WAN) ◄──Ethernet── Raspberry Pi

20. Make sure that you are on the WaterlooRocketry network: ``ping -c 5 192.168.0.1``

    Example output:

    .. code-block:: text

      PING 192.168.0.1 (192.168.0.1): 56 data bytes
      64 bytes from 192.168.0.1: icmp_seq=0 ttl=64 time=1.913 ms
      ...
      5 packets transmitted, 5 packets received, 0.0% packet loss

21. Connect the Raspberry Pi USB-C power cable. Wait approximately 1 to 2 minutes for the Raspberry Pi to start.
22. Make sure that the Raspberry Pi is online: ``ping -c 5 daq.local``.
    You must see replies, as in step 20.
23. If step 22 fails, power-cycle the Raspberry Pi (**not EGSE**) and wait 3 to 5 minutes more.
    If it still fails, stop and ask the software or electrical leads for help in the ``#software`` or ``#electrical`` Slack channel.
24. Log in to the Raspberry Pi with SSH: ``ssh daq@daq.local``. Ask the software or electrical leads for the password in the ``#software`` or ``#electrical`` Slack channel.

    * If SSH asks ``Are you sure you want to continue connecting (yes/no/[fingerprint])?``, type ``yes``.
    * If SSH shows ``WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!``, the Raspberry Pi has a new key because you reimaged it.
      Run ``ssh-keygen -R daq.local`` on the provisioning computer, then log in again.

25. On the Raspberry Pi, do these checks:

    a. ``ping -c 5 192.168.0.1``. This command must succeed.
    b. ``ip addr``. Find the ``eth0`` interface. It must have the address ``192.168.0.100``:

       .. code-block:: text

          2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
              inet 192.168.0.100/24 brd 192.168.0.255 scope global dynamic noprefixroute eth0

    c. ``sudo raspi-config``. Select **Localisation Options** > **Change Wi-fi Country** > **CA Canada** > **OK** > **Finish**.
       This unblocks Wi-Fi.
    d. ``sudo rfkill unblock all``
    e. ``sudo rfkill list``. No device must show ``blocked: yes``.
       If a device is blocked, do step d again. If it is still blocked, stop and get help.
    f. ``sudo nmcli radio wifi on``
    g. ``sudo nmcli device``. You must see ``eth0`` connected to ``Wired connection 1``, and a Wi-Fi device that is
       ``disconnected``, but not ``unavailable``:

       .. code-block:: text

          DEVICE         TYPE      STATE                   CONNECTION
          eth0           ethernet  connected               Wired connection 1
          wlan0          wifi      disconnected            --
          lo             loopback  connected (externally)  lo

    h. ``exit``

26. Connect the Raspberry Pi to the internet. If the ``UniversityOfWaterloo`` network is available, skip this step.
    The Raspberry Pi connects to it automatically after step 27.
    Otherwise, log in with ``ssh daq@daq.local`` and run these commands.
    Replace ``YOUR_SSID`` and ``YOUR_PASSWORD`` with the Wi-Fi network name and password.

    a. ``sudo nmcli device wifi connect "YOUR_SSID" password "YOUR_PASSWORD"``
    b. ``sudo nmcli connection modify "YOUR_SSID" ipv4.route-metric 50``
    c. ``sudo nmcli connection modify "YOUR_SSID" ipv6.route-metric 50``
    d. ``sudo nmcli connection down "YOUR_SSID"``
    e. ``sudo nmcli connection up "YOUR_SSID"``
    f. Wait approximately 30 seconds. Then run ``ping -c 5 google.ca``. This command must succeed.
    g. ``exit``

27. On the provisioning computer, in the ``daq-raspi-deploy`` folder, run the Ansible playbook:

    .. code-block:: bash

       uv run ansible-playbook -i inventory.yml main.yml --skip-tags "tailscale" -K -k

    At ``SSH password:``, type the DAQ password. At ``BECOME password[defaults to SSH password]:``, press Enter.

28. Wait until the playbook is complete. It can take a long time, and it reboots the Raspberry Pi one time.
    At the end, make sure that the ``PLAY RECAP`` line shows ``unreachable=0`` and ``failed=0``. The other numbers can be different:

    .. code-block:: text

       PLAY RECAP *********************************************************************
       daq    : ok=52   changed=31   unreachable=0    failed=0    skipped=4    rescued=0    ignored=1

29. Create the sensor configuration file. Log in with ``ssh daq@daq.local``, then:

    a. ``ls``. You must see the ``omnibus-deploy`` folder.
    b. ``cd omnibus-deploy``
    c. ``cp config/config.py.example config/config.py``
    d. ``sudo reboot``

30. After the reboot, log in with ``ssh daq@daq.local`` and do these checks:

    a. ``docker ps -a --format "table {{.Names}}\t{{.Status}}"``. All containers must show ``Up``.
       No container must show ``Restarting``:

       .. code-block:: text

          NAMES                                     STATUS
          omnibus-deploy-daqms-1                    Up 2 minutes
          omnibus-deploy-omnibus-ws-bridge-1        Up 2 minutes
          omnibus-deploy-omnibus-source-ljm-1       Up 2 minutes
          omnibus-deploy-omnibus-globallog-1        Up 2 minutes
          omnibus-deploy-omnibus-ws-server-1        Up 2 minutes
          omnibus-deploy-parsley-source-injector-1  Up 2 minutes
          omnibus-deploy-parsley-source-upper-1     Up 2 minutes
          omnibus-deploy-omnibus-server-1           Up 2 minutes
          code-server                               Up 2 minutes

       If ``omnibus-source-ljm`` restarts, the sensor configuration is probably wrong.
       The :doc:`sensor-configuration` procedure fixes it.

    b. ``ls ~/omnibus-images``. You must see 7 ``.tar`` files, one for each Omnibus image.

31. In a web browser, go to http://daq.local:8080. Make sure that DAQms connects,
    and that the sensors in ``config.py`` appear when you add sensors.

Back Up the microSD Card
^^^^^^^^^^^^^^^^^^^^^^^^

32. Shut down the Raspberry Pi. Log in with ``ssh daq@daq.local``, then:

    a. Only if you added a Wi-Fi network in step 26: ``sudo nmcli connection delete "YOUR_SSID"``
    b. ``sudo shutdown now``

33. Wait approximately 1 minute until the Raspberry Pi is fully off. Then disconnect its USB-C power cable.
34. Remove DAQ PC SD 1 from the Raspberry Pi and put it into the provisioning computer.
35. **Unmount, but do not eject,** all volumes of the card:

    * macOS: ``sudo diskutil unmountDisk /dev/diskX``
    * Linux: ``sudo umount /dev/sdXY`` for each partition
    * Windows, in an Administrator PowerShell:

      a. ``diskpart``
      b. ``list volume``. Find the microSD card.
      c. ``select volume X``. Use the volume number from the previous step.
      d. ``remove letter=X``. Use the drive letter of the volume.
      e. ``exit``

36. Open a terminal in a folder on the provisioning computer that **will not be deleted by accident**.
37. Copy the full card to a compressed image file:

    .. code-block:: bash

       dd if=[SD CARD IDENTIFIER] bs=4M | gzip -c > DAQ-OS-IMAGE-[YYYY]-[MM]-[DD]-[Test/Launch Identifier]-[universe commit hash].img.gz

    The ``[SD CARD IDENTIFIER]`` is different on each platform. Use the whole disk, not a partition:

    * macOS: ``/dev/rdiskX``. Find ``X`` with ``sudo diskutil list``. Do not use a partition such as ``/dev/disk4s1``.
      ``rdisk`` is faster than ``disk``.
    * Linux: ``/dev/sdX``. Find it with ``sudo fdisk -l``. Do not use a partition such as ``/dev/sda1``.
    * Windows: follow the instructions for `dd for Windows <http://www.chrysocome.net/dd>`_. Still use Git Bash for the command.

    On macOS and Linux, run ``dd`` with ``sudo``. On Windows, use an Administrator Git Bash window.

    The command shows no output until it is complete. It takes approximately 20 minutes and makes an 8 to 9 GB file.
    To see progress, add ``status=progress`` on Linux, or ``--progress`` with dd for Windows.

38. Remove DAQ PC SD 1. Put DAQ PC SD 2 into the provisioning computer.
39. Use Raspberry Pi Imager to write the **image from step 37** to DAQ PC SD 2.
    Select **Use Custom** and select the ``DAQ-OS-IMAGE-[...].img.gz`` file.
40. Eject DAQ PC SD 2, if it is not already ejected.
41. Make sure that the Raspberry Pi USB-C power cable is disconnected.
    Put DAQ PC SD 2 into the microSD card slot of the Raspberry Pi. **Do not force the card in.**
42. Connect the Raspberry Pi USB-C power cable. Wait approximately 1 minute for the Raspberry Pi to start.
43. Log in with ``ssh daq@daq.local`` and do these checks:

    a. ``docker ps -a --format "table {{.Names}}\t{{.Status}}"``. All containers must show ``Up``, as in step 30.
    b. ``ip addr``. ``eth0`` must have the address ``192.168.0.100``.
    c. ``ping -c 5 192.168.0.1``. This command must succeed.
    d. ``sudo raspi-config``. Select **Advanced Options** > **Expand Filesystem**.
       This makes the file system use all of DAQ PC SD 2, if it is larger than DAQ PC SD 1.
    e. ``sudo reboot``

44. In a web browser, go to http://daq.local:8080. Make sure that DAQms connects,
    and that the sensors in ``config.py`` appear when you add sensors.
45. Leave DAQ PC SD 2 in the Raspberry Pi. Put DAQ PC SD 1 in the "SOFTWARE" bin.
    Keep the image file from step 37 in a safe location until the operations are complete.
46. Power off EGSE.
47. Complete `Appendix A: DAQ Towerside Software Configuration <https://docs.google.com/document/d/1-1sYyBhg22DjUSoIiEgljnt-mIqE6cLNasndFPfm0uM/edit?tab=t.knphgu7a080p>`_.
    Sign it, and attach it to the inside of the EGSE panel.

.. warning::

   Do not reuse a microSD card image from a past operation. The image format can change.
   ``daq-raspi-deploy`` is the source of truth for all operating system configuration.

Operator Sign-Off
-----------------

.. list-table::
   :widths: 30 25 25 20
   :header-rows: 1

   * -
     - Name
     - Signature
     - Date and Time
   * - Procedure completed by
     -
     -
     -
   * -
     -
     -
     -
