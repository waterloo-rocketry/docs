Calibrations
============

This page is the official list of calibrations for all known DAQ sensors.
Before this page, the calibrations were only in the example configuration files of Omnibus.
Copy the **Calibration** column into the ``Sensor(...)`` line in ``config.py`` (see :doc:`operations/sensor-configuration`).

.. contents:: Table of Contents
   :depth: 2
   :local:

How a Calibration Works
-----------------------

The LabJack measures a voltage. The calibration converts the voltage into a value with a unit:

.. code-block:: text

   LabJack voltage (V) ──► calibration ──► value (psi, kg, C, ...) ──► DAQms and log files

LinearCalibration
^^^^^^^^^^^^^^^^^

.. code-block:: python

   LinearCalibration(slope, offset, unit)

The value is ``slope × voltage + offset``.

* ``slope``: units per volt. A number, or a Python expression such as ``1/100*1450/0.016``.
* ``offset``: the value when the voltage is 0 V, in the same unit.
* ``unit``: the unit text, such as ``"psi"``. DAQms shows it after the sensor name.

Use these formulas to make a calibration for a new sensor:

.. list-table::
   :widths: 25 40 35
   :header-rows: 1

   * - Sensor output
     - Slope
     - Offset
   * - 4-20 mA, range 0 to *FS*, through a resistor of *R* Ω (100 Ω on the patch panel)
     - ``1/R*FS/0.016``
     - ``-0.004*FS/0.016``
   * - Bridge (load cell or strain gauge), capacity *C*, sensitivity *S* mV/V, excitation *E* V
     - ``C / (S/1000*E)``
     - ``0``, or a tare value that you measure
   * - Voltage, range 0 to *FS* for 0 to *Vmax* volts
     - ``FS/Vmax``
     - ``0``

For example, an IFM PT5402 has a range of 0 to 1450 psi. On a patch panel 4-20 mA port (100 Ω), its slope is
``1/100*1450/0.016`` = 906.25 psi/V, and its offset is ``-0.004*1450/0.016`` = -362.5 psi.
At 4 mA, the LabJack reads 0.4 V, and the value is 906.25 × 0.4 - 362.5 = 0 psi.

ThermistorCalibration
^^^^^^^^^^^^^^^^^^^^^

.. code-block:: python

   ThermistorCalibration(voltage, resistance, B, r_inf)

Use this calibration for a thermistor in a voltage divider. The unit is always ``"C"``. You do not give a unit.

.. code-block:: text

   voltage (supply) ── thermistor ──┬── resistance ── GND
                                    │
                                    └──► LabJack AIN (measured voltage)

* ``voltage``: the supply voltage of the divider, in volts.
* ``resistance``: the fixed resistor between the AIN pin and ground, in ohms.
* ``B``: the B constant (beta) of the thermistor, from its datasheet.
* ``r_inf``: ``R25 × e^(-B / 298.15)``, where ``R25`` is the thermistor resistance at 25 °C.
  For a 10 kΩ thermistor with B = 3434, ``r_inf`` = 0.099524.

The software calculates the thermistor resistance from the measured voltage.
Then it calculates the temperature with the B-parameter equation: ``T = B / ln(R_thermistor / r_inf) - 273.15``.
If the measured voltage is equal to or higher than ``voltage``, the calculated resistance is not valid and the value is 0.

Example: ``ThermistorCalibration(5, 10000, 3434, 0.099524)`` is a 10 kΩ, B = 3434 thermistor,
with a 5 V supply and a 10 kΩ resistor to ground.

Input Range
^^^^^^^^^^^

The LabJack accepts an input range of ``10``, ``1``, ``0.1``, or ``0.01`` V. The tables below give a range
for the LabJack. Older NI configurations used ``0.2``, ``2``, and ``5``. These values do not work on the LabJack.

Pressure Transducers
--------------------

.. list-table::
   :widths: 20 16 22 8 8 6 10 10
   :header-rows: 1

   * - Sensor
     - Output
     - Calibration
     - Slope
     - Offset
     - Unit
     - Connection
     - Range
   * - IFM PT5402
     - 4-20 mA, 0-1450 psi
     - ``LinearCalibration(1/100*1450/0.016, -0.004*1450/0.016, "psi")``
     - 906.25
     - -362.5
     - psi
     - SINGLE
     - 10
   * - IFM PT2402
     - 4-20 mA, 0-1000 psi
     - ``LinearCalibration(1/100*1000/0.016, -0.004*1000/0.016, "psi")``
     - 625
     - -250
     - psi
     - SINGLE
     - 10
   * - TDL35, TDM51, TDH40-B-G-3000-03-A00-5
     - 4-20 mA, 0-3000 psi
     - ``LinearCalibration(1/100*3000/0.016, -0.004*3000/0.016, "psi")``
     - 1875
     - -750
     - psi
     - SINGLE
     - 10
   * - Kulite ETM-375-70BARSG
     - 0-5 V, 0-70 bar
     - ``LinearCalibration(70/5 * 14.5038, 0, "psi")``
     - 203.053
     - 0
     - psi
     - DIFFERENTIAL
     - 10
   * - Perseus, 1500 psi, 75 mV full scale at 10 V, run at 12 V
     - Bridge, 0-90 mV
     - ``LinearCalibration(1500 / (0.075 / 10 * 12), 0, "psi")``
     - 16666.7
     - 0
     - psi
     - DIFFERENTIAL
     - 0.1
   * - BSP008Z (transducer with display)
     - 0-10 V, 0-5800 psi
     - ``LinearCalibration(5800 / 10, 0, "psi")``
     - 580
     - 0
     - psi
     - SINGLE
     - 10

Flowmeters
----------

.. list-table::
   :widths: 20 16 22 8 8 6 10 10
   :header-rows: 1

   * - Sensor
     - Output
     - Calibration
     - Slope
     - Offset
     - Unit
     - Connection
     - Range
   * - Endress+Hauser Promass 83
     - 4-20 mA, 0-2600 kg/h (configurable on the flowmeter)
     - ``LinearCalibration(1/100*(2600/3600)/0.016, -0.004*(2600/3600)/0.016, "kg/s")``
     - 0.451389
     - -0.180556
     - kg/s
     - SINGLE
     - 10

If you change the flowmeter range, replace ``2600`` with the new range in kg/h.

Load Cells
----------

A non-zero offset is a tare value that was measured
for that load cell.

.. list-table::
   :widths: 20 16 22 8 8 6 10 10
   :header-rows: 1

   * - Sensor
     - Output
     - Calibration
     - Slope
     - Offset
     - Unit
     - Connection
     - Range
   * - Omega LC-103B, 200 lb
     - 3 mV/V at 12 V
     - ``LinearCalibration((200/2.205) / (3/1000*12), -1.9, "kg")``
     - 2519.53
     - -1.9
     - kg
     - DIFFERENTIAL
     - 0.1
   * - Omega LC-103B, 1000 kg
     - 3 mV/V at 12 V
     - ``LinearCalibration((1000) / (3/1000*12), 0, "kg")``
     - 27777.8
     - 0
     - kg
     - DIFFERENTIAL
     - 0.1
   * - WIKA F2802, 1000 N
     - 1.9985 mV/V at 10 V
     - ``LinearCalibration((1000/9.81) / ((1.9985/1000)*10), 0, "kg")``
     - 5100.67
     - 0
     - kg
     - DIFFERENTIAL
     - 0.1
   * - Anyload 101NSGS, 250 lb
     - 12 V excitation
     - ``LinearCalibration(1000, 0, "kg")``
     - 1000
     - 0
     - kg
     - DIFFERENTIAL
     - 0.1
   * - Amcells STS, 200 lb
     - 3 mV/V at 12 V
     - ``LinearCalibration((200/2.2) / ((3.0/1000)*12), 0, "kg")``
     - 2525.25
     - 0
     - kg
     - DIFFERENTIAL
     - 0.1
   * - Flintec ULB, 100 kg
     - 1.99982 mV/V at 12 V
     - ``LinearCalibration((100) / ((1.99982/1000)*12), 0, "kg")``
     - 4167.04
     - 0
     - kg
     - DIFFERENTIAL
     - 0.1
   * - Tower disk load cell (model unknown), about 200 kg
     - About 1 mV/V at 12 V
     - ``LinearCalibration((200) / (1/1000*12), 0, "kg")``
     - 16666.7
     - 0
     - kg
     - DIFFERENTIAL
     - 0.1
   * - Honeywell S-type, 1000 N
     - 2.002 mV/V at 10 V, with a 1.6 linearity factor found by test
     - ``LinearCalibration(1.6*(1000/9.81)/(2.002/1000*10), -0.7, "kg")``
     - 8146.8
     - -0.7
     - kg
     - DIFFERENTIAL
     - 0.1
   * - CAS BSA-5KLB, 5000 lbf
     - 3 mV/V at 12 V
     - ``LinearCalibration((5000/2.205) / (3/1000*12), -20, "kg")``
     - 62988.2
     - -20
     - kg
     - DIFFERENTIAL
     - 0.1
   * - Omega LC501, 2000 lbf
     - 3 mV/V at 12 V
     - ``LinearCalibration((2000/2.205) / (3/1000*12), -7.4, "kg")``
     - 25195.3
     - -7.4
     - kg
     - DIFFERENTIAL
     - 0.1
   * - Omega LCEC, 250 lb
     - 3 mV/V at 12 V
     - ``LinearCalibration((250 / 2.205) / (3/1000*12), 0, "kg")``
     - 3149.41
     - 0
     - kg
     - DIFFERENTIAL
     - 0.1

.. note::

   The example configuration does not show how the Anyload 101NSGS slope of 1000 was found.
   The tower disk load cell calculation is in
   `this spreadsheet <https://docs.google.com/spreadsheets/d/1CjHpVej8-5QckUuJ_1ToOswU6ueGZGIw2nW77NxCvWc/edit#gid=0>`_.

Temperature Sensors
-------------------

.. list-table::
   :widths: 20 16 22 8 8 6 10 10
   :header-rows: 1

   * - Sensor
     - Output
     - Calibration
     - Slope
     - Offset
     - Unit
     - Connection
     - Range
   * - Thermocouple with Spidey Sense R3 and 0-5 V converter board
     - 0-5 V, -100 to 1100 C
     - ``LinearCalibration(1200/5, -100, "C")``, plus a cold junction correction per channel (see below)
     - 240
     - -100
     - C
     - SINGLE
     - 10
   * - Thermocouple with blue 4-20 mA converter, 220 Ω resistor
     - 4-20 mA, 0-1300 C
     - ``LinearCalibration(1/220*1300/0.016, -0.004*1300/0.016, "C")``
     - 369.318
     - -325
     - C
     - SINGLE
     - 10
   * - K-type thermocouple, connected directly
     - 41 µV/C, let CJC_TEMP be the reading from CJC sensor
     - ``LinearCalibration(1 / (41 / 1000 / 1000), CJC_TEMP, "C")``
     - 24390.2
     - CJC_TEMP
     - C
     - DIFFERENTIAL
     - 0.1
   * - Vent thermistor, 10 kΩ resistor to ground, 5 V supply
     - Voltage divider
     - ``ThermistorCalibration(5, 10000, 3434, 0.099524)``
     - n/a
     - n/a
     - C
     - SINGLE
     - 10
   * - LM34CAZ cold junction compensation (CJC) sensor
     - 10 µV/F, 0-300 F (converted to C in this config). 
     - ``LinearCalibration(5/9*1/(10/1000), -17.7778, "C")``
     - 55.5556
     - -17.7778
     - C
     - SINGLE
     - 10

.. note::

    The cold junction of a K-type thermocouple is the screw terminal on the LabJack mux it is connected to. 
    The CJC sensor sits on one of the muxes and measures the cold junction temperature, which is the offset in the LinearCalibration.

Spidey Sense R3 channels had these per-channel offsets in the example configuration. Each offset is ``-100 + (23.4 - X)``, where X is a value recorded for that channel:

.. list-table::
   :widths: 30 50 20
   :header-rows: 1

   * - Channel
     - Calibration
     - Offset
   * - TC 1 (Vent TC)
     - ``LinearCalibration(1200/5, -100 + (23.4 - -18), "C")``
     - -58.6
   * - TC 2 (CC Temp A)
     - ``LinearCalibration(1200/5, -100 + (23.4 - -3), "C")``
     - -73.6
   * - TC 3 (CC Temp B)
     - ``LinearCalibration(1200/5, -100 + (23.4 - -24), "C")``
     - -52.6
   * - TC 4 (CC Temp C)
     - ``LinearCalibration(1200/5, -100, "C")``
     - -100

.. note::

   The blue 4-20 mA converter calibration uses a 220 Ω resistor. On a patch panel 4-20 mA port, the resistor is 100 Ω.
   In that case, change ``1/220`` to ``1/100``. The slope then becomes 812.5, and the offset stays -325.

Other Sensors
-------------

.. list-table::
   :widths: 20 16 22 8 8 6 10 10
   :header-rows: 1

   * - Sensor
     - Output
     - Calibration
     - Slope
     - Offset
     - Unit
     - Connection
     - Range
   * - Adafruit anemometer (m/s)
     - 0.4-2 V, 0-32.4 m/s, with a 0.725 correction factor
     - ``LinearCalibration(32.4 / (2 - 0.4) / 0.725, -0.4 * 32.4 / (2 - 0.4) / 0.725, "m/s")``
     - 27.931
     - -11.1724
     - m/s
     - SINGLE
     - 10
   * - Adafruit anemometer (mi/hr)
     - Same as above
     - ``LinearCalibration((32.4 / (2 - 0.4) / 0.725)*2.24, (-0.4 * 32.4 / (2 - 0.4) / 0.725)*2.24, "mi/hr")``
     - 62.5655
     - -25.0262
     - mi/hr
     - SINGLE
     - 10
   * - Hall sensor, 5 V input
     - 0-5 V
     - ``LinearCalibration(1000, 0, "mV")``
     - 1000
     - 0
     - mV
     - SINGLE
     - 10

The hall sensor reads below approximately 1000 mV or above approximately 4000 mV when closed,
and approximately 2500 mV when open.

Voltage and Current Monitors
----------------------------

These sensors monitored power on older DAQ and GSE hardware. They are listed as a record.

.. list-table::
   :widths: 30 40 10 10 10
   :header-rows: 1

   * - Sensor
     - Calibration
     - Slope
     - Offset
     - Unit
   * - Power in, +12 V, +5 V (3:1 divider)
     - ``LinearCalibration(3, 0, "V")``
     - 3
     - 0
     - V
   * - GSPD total current
     - ``LinearCalibration(1/(100*0.0016), 0, "A")``
     - 6.25
     - 0
     - A
   * - GSPD +5 V current
     - ``LinearCalibration(1/(100*0.01), 0, "A")``
     - 1
     - 0
     - A
   * - GSPD +24 V current
     - ``LinearCalibration(1/(100*0.04), 0, "A")``
     - 0.25
     - 0
     - A
   * - GSPD +12 V sense (7.47 kΩ / 10.1 kΩ divider)
     - ``LinearCalibration((7470+10100)/10100, 0, "V")``
     - 1.7396
     - 0
     - V
   * - GSPD temperature, injector valve (raw voltage)
     - ``LinearCalibration(1, 0, "V")``
     - 1
     - 0
     - V

Past Sensor-Specific Calibrations
---------------------------------

These calibrations were measured for one specific sensor at one test. They are listed as a record.
Do not use them for a different sensor of the same model. Use the standard calibrations above instead.

.. list-table::
   :widths: 30 45 10 10 5
   :header-rows: 1

   * - Sensor (date calibrated)
     - Calibration
     - Slope
     - Offset
     - Unit
   * - Honeywell S-type, fuel tank mass (2022-03-13)
     - ``LinearCalibration(5116, -0.94, "kg")``
     - 5116
     - -0.94
     - kg
   * - Big Omega S-type, 1000 kg, 2.9991 mV/V at 10 V
     - ``LinearCalibration(1000 / (2.9991 / 1000 * 10), -10.1, "kg")``
     - 33343.3
     - -10.1
     - kg
   * - Thrust load cell (2021-07-17, rough)
     - ``LinearCalibration(65445, -20.9, "lbs")``
     - 65445
     - -20.9
     - lbs
   * - PNew (PT-5), ox injector, 98.1 Ω resistor
     - ``LinearCalibration(1/98.1*3000/0.016, -0.004*3000/0.016, "psi")``
     - 1911.31
     - -750
     - psi
   * - PNew3 (PT-3), fuel tank, 98.0 Ω resistor
     - ``LinearCalibration(1/98.0*3000/0.016, -0.004*3000/0.016, "psi")``
     - 1913.27
     - -750
     - psi
   * - PNew2, fuel injector, and PNew4, ox tanks, 98.3 Ω resistor
     - ``LinearCalibration(1/98.3*3000/0.016, -0.004*3000/0.016, "psi")``
     - 1907.43
     - -750
     - psi
   * - P5 (PT-2), ox tank (2022-03-25)
     - ``LinearCalibration(600, -54.9, "psi")``
     - 600
     - -54.9
     - psi
   * - SP1 (PT-1), ox fill (2022-03-25)
     - ``LinearCalibration(167706, -91.5, "psi")``
     - 167706
     - -91.5
     - psi
   * - Pneumatic pressure (2021-07-13)
     - ``LinearCalibration(35.3, -34.2, "psi")``
     - 35.3
     - -34.2
     - psi
   * - T8, tank heating thermistor
     - ``ThermistorCalibration(10000, 3434, 0.099524)``
     - n/a
     - n/a
     - C

.. note::

   The T8 calibration was written for an older version of ``ThermistorCalibration`` without the ``voltage`` argument.
   To use it now, add the divider supply voltage as the first argument.
