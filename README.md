# Electrical Systems Simulations

Simulink models of DC shunt motors and transformers. Individual assignment for EE042-3-2-IES Introduction to Electrical Systems by Maia Mohamed Ahmed Taha Elbanna.

## DC shunt motor speed control

`dc_shunt_motor.slx` compares two 240 V, 1750 RPM motors (5 hp and 10 hp) to study speed control by:

- Armature resistance
- Field resistance
- Supply voltage

![DC shunt motor model](images/dc-shunt-motor.png)

## Transformer tests

`transformers.slx` runs open-circuit and short-circuit tests on two transformer setups, used to calculate core and winding parameters and efficiency.

![Transformer models](images/transformers.png)

## Run it

You need MATLAB R2024b or later with Simulink and Simscape Electrical. Open a `.slx` file and click **Run**.
