# 8:1 Multiplexer Implementation using 4:1 and 2:1 Multiplexers

## Project Overview

This project implements an **8:1 Multiplexer using hierarchical design** by combining **4:1 MUX and 2:1 MUX** blocks. The design is created and simulated using **Cadence Virtuoso**. Transient analysis is performed to verify the correct functionality of the circuit.

## Project Type

Group Project

## Team Members

* Dhruti Yelandur
* Raghavendra
* Honnashree S R

## Objective

* To design an **8:1 Multiplexer** using smaller multiplexers.
* To understand **hierarchical circuit design** in DVLSI.
* To perform **transient analysis** to verify circuit functionality.

## Theory

An **8:1 multiplexer** selects one out of eight input signals and forwards it to a single output based on the values of three select lines (**S2, S1, S0**).

Data Inputs: I0, I1, I2, I3, I4, I5, I6, I7
Select Lines: S2, S1, S0
Output: Y

In this design:

* Two **4:1 multiplexers** handle the eight inputs.
* One **2:1 multiplexer** selects between the outputs of the 4:1 MUX blocks.

## Tools Used

* Cadence Virtuoso
* DVLSI Design Environment

## Simulation

The circuit was simulated using **Cadence Virtuoso** and **transient analysis** was performed to observe the time-domain behavior of the multiplexer.

## Applications

* Data routing
* Communication systems
* Computer memory selection
* Digital signal processing systems

## Conclusion

The **8:1 multiplexer was successfully implemented using 4:1 and 2:1 multiplexers**. Transient simulation results verified that the correct input signal is selected based on the select line values.

## Project Year

 April 2024
