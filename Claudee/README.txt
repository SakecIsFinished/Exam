LTspice ASC Practical Schematics
=================================

HOW TO RUN
----------
1. Extract the ZIP file.
2. Open LTspice.
3. Select File > Open.
4. Select the required .asc schematic.
5. Click Run (running-man icon).
6. Click a wire/node to plot its voltage. Use Plot Settings > Add Trace if needed.
7. For AC filter circuits, click Run and select V(out) in the waveform viewer.
8. For operating-point circuits, open View > SPICE Error Log to inspect node voltages.
9. For the R-2R DAC, edit the DC values of VB3, VB2, VB1 and VB0 (0 or 5), save,
   and run again.

EXPECTED OUTPUTS
----------------
01 Inverting amplifier:
   Vin = 0.1 V, Rin = 10k, Rf = 100k.
   Expected Vout approximately -1.0 V; gain = -10; 180-degree phase inversion.

02 Non-inverting amplifier:
   Vin = 0.1 V, R1 = 10k, Rf = 100k.
   Expected Vout approximately +1.1 V; gain = 11; in phase.

03 Voltage-to-current:
   Vin = 2 V, Rsense = 1k.
   Expected load current approximately 2 mA.

04 Current-to-voltage:
   Iin = 10 uA, Rf = 100k.
   Expected Vout approximately -1.0 V.

05 Low-pass filter:
   R = 1k, C = 100nF.
   Cutoff frequency approximately 1.59 kHz. Low frequencies pass.

06 High-pass filter:
   R = 1k, C = 100nF.
   Cutoff frequency approximately 1.59 kHz. High frequencies pass.

07 4-20mA input conditioner:
   100-ohm sense resistor.
   4mA -> 0.4V; 8mA -> 0.8V; 12mA -> 1.2V;
   16mA -> 1.6V; 20mA -> 2.0V before the RC filter/buffer.

08 4-bit R-2R DAC:
   R = 1k, 2R = 2k, Vref = 5V.
   Ideal output magnitude: 0000=0V, 0001=0.625V, 0010=1.25V,
   0100=2.5V, 1000=5V, 1111=9.375V. Inverting summing output is negative.

NOTE
----
Op-amps use the LTspice opamp2 symbol with an ideal model (IDEALOP) embedded in each
schematic, on +/-15 V supplies. They are not 741 or AD8515 manufacturer models.
