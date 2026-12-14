# Two-Digit Beam-Break Visitor Counter

A breadboarded digital counter that counts the people who walk through a doorway. A laser shines across the opening into an LDR receiver on the other side. Each time someone breaks the beam, the count goes up by one, from 00 to 99, and wraps back to 00. One button clears the display.

Everything after the sensor is discrete logic and one timer: eight J-K flip-flops hold the count, two BCD-to-seven-segment decoders drive the displays, and a 555 turns the messy output of the light sensor into one clean pulse per visitor.

<img width="1280" height="960" alt="breadboard-overview" src="https://github.com/user-attachments/assets/de12c43b-6f44-4ae7-93e4-e9d431d02293" />
Course project for CCE 321, Logic Circuits 2, Faculty of Engineering, Suez Canal University.

## What it does

- Counts visitors by breaking a light beam, not by pressing a button.
- Shows the running total on two common-anode seven-segment displays, 00 to 99.
- Wraps from 99 back to 00 without any help.
- Clears to 00 at the press of one button.
- Holds the count in the flip-flops themselves. There is no microcontroller, no memory chip and no code. The only inputs are the beam and the reset button.
- Runs from a 9 V battery, with a 5 V regulator feeding the logic and both optical modules.

## Block diagram

The signal path, in order:

```
laser (HW-493)  ->  beam across the doorway  ->  LDR + LM393 receiver (DO)
      ->  555 monostable, one pulse per break  ->  units digit (MOD-10, 4 x 74LS76)
      ->  carry  ->  tens digit (MOD-10, 4 x 74LS76)
      ->  2 x 74LS47  ->  2 x seven-segment display
```

The laser is on continuously, so there is nothing to modulate and nothing to synchronise. The receiver compares the light on its sensor against a level set by its trim pot and puts the result out as a logic level on DO, which goes low when the beam is broken. The 555 turns that into exactly one pulse of fixed width per break, and that pulse is the clock of the units digit. The units digit counts ten states and carries into the tens digit, so two digits in cascade count 00 to 99. Each digit feeds a 74LS47, which sinks the segments of a common-anode display through 220 Ω resistors.

<img width="1280" height="778" alt="block-diagram" src="https://github.com/user-attachments/assets/e10cd6ba-467e-4f9e-95c5-71c0dcd0ee28" />
This sheet shows the counter itself, with the decoder drawn as a block. The clock input on the left is the pulse coming out of the 555. The 74LS47 chip version of the decoder is on the schematic below, and the gates inside the block are drawn separately in <img width="715" height="610" alt="decoder-gate-level" src="https://github.com/user-attachments/assets/753fef9b-ad2c-4d23-acc2-dc9d3e08c1f9" />
## Schematic

The chip-level schematic: two decade counters of four 74LS76 each, the 74LS00 and 74LS08 clear logic, two 74LS47 drivers with their segment resistors, and the reset network.

<img width="2020" height="1420" alt="schematic" src="https://github.com/user-attachments/assets/c3a3a5ca-2ef0-4e1c-97b2-b01e89c73321" />
A printable PDF of the same drawing is in the repository as [Project Logic 2.pdf](https://github.com/user-attachments/files/36298069/Project.Logic.2.pdf).

### A note on the drawing and the built circuit

The schematic is the counter, not the sensor. It puts a push button on U1:A pin 1, the clock input of the units digit, so the counter can be stepped by hand in simulation. In the built circuit that point is fed from the receiver through the 555 instead, and the schematic has no laser, no receiver and no 555 at all. That one stage is the only difference between the drawing and the board in the photograph: the logic, the pin numbers and the count sequence are the same in both.

The schematic also hides the supply pins and the decoupling capacitors, because the simulation library does that for the 74LS parts. A real build needs VCC and GND on every package, a 100 nF capacitor next to each IC, and a common ground shared by the logic and both optical modules.

## Parts list

| Qty | Part | Where it is used |
| --- | --- | --- |
| 1 | HW-493 laser module, 650 nm | Transmitter, at one side of the doorway, on continuously from +5 V |
| 1 | LDR light sensor module with LM393 comparator | Receiver, at the other side. Trim pot sets the threshold, DO is the output |
| 1 | NE555 timer | Monostable between the receiver and the units digit |
| 1 | Resistor and capacitor for the 555 timing network | Set the pulse width, see <img width="800" height="451" alt="309fb844-2180-4af2-87d9-ea0422add4a6" src="https://github.com/user-attachments/assets/b6aebe91-dd7a-4636-953f-7cf4deabc28d" /> |
| 4 | 74LS76 dual J-K flip-flop (U1, U2, U8, U9) | Eight flip-flops, the counter itself |
| 1 | 74LS00 quad NAND (U3) | Detects the count 1010 in each digit |
| 1 | 74LS08 quad AND (U4) | Gates that detection with the reset line to drive the clear |
| 2 | 74LS47 BCD to seven-segment decoder/driver (U6, U7) | One per digit, active-low segment outputs |
| 14 | 220 Ω resistor (R1 to R14) | Segment current limiting, seven per digit |
| 1 | 10 kΩ resistor (R15) | Pull-up for the reset button |
| 2 | Seven-segment display, common anode | One per digit: U6's display is the units digit, U7's the tens digit |
| 1 | Momentary push button | Reset to 00 |
| 9 | 100 nF ceramic capacitor | One per IC, decoupling. Not drawn on the schematic |
| 1 | 9 V battery and clip, 5 V regulator | Supply. The regulator is the TO-220 part at the left of the board |
| 1 | Breadboard and jumper wires | The build is entirely through-hole on breadboard |

Reference designators follow the schematic: U1 and U2 are the units digit, U8 and U9 the tens digit, U3 and U4 the clear logic, U6 and U7 the decoders. R16, a second 10 kΩ resistor on the drawing, is the pull-up for the button that stands in for the receiver, so it does not appear on the built board.

## How it works

### Sensing the beam

The optical front end is two ready-made modules. The transmitter is an HW-493 laser module, a 650 nm diode with its driver on a small board, run from the same +5 V rail as the logic and left on all the time.

The receiver is an LDR module built around an LM393 comparator. The LDR and a fixed resistor form a divider, the comparator compares that divider against the level set by the module's trim pot, and the result appears at the digital output DO. The trim pot is adjusted so that the beam's own brightness and the room lighting both sit well clear of the threshold: bright enough that "beam present" is unambiguous, and dark enough that a hand across the opening switches the output.

The timer needs a falling edge at its trigger, and the module in this build provides one: the beam is broken, DO falls, the timer fires. A module of the opposite polarity would need a single inverter between DO and pin 2 of the timer. This build did not need one.

DO is a logic level, not a pulse. While a person crosses the opening the light on the LDR falls and rises over tens of milliseconds, and anyone who passes through the beam in stages, an arm and then the body, makes the output cross its threshold more than once. Counting those crossings directly would count one visitor several times, and the fault would look like a counting error in the display rather than a fault in the sensor. The stage that prevents it is the 555.

### Pulse shaping: the 555 monostable

The receiver is not wired to the counter directly. DO drives the trigger input, pin 2, of an NE555 wired as a monostable, and the timer output on pin 3 drives U1:A pin 1, the clock of the units digit. Each break produces exactly one output pulse of fixed width, whatever the receiver does while the beam is being crossed.

A monostable does this because its pulse width is set by its own RC network and not by the input. The trigger only starts the pulse, the pulse runs to completion, and the trigger is inhibited while it runs, so everything the receiver does inside that window is ignored. One crossing, one pulse, one count. The count is taken at the trailing edge of the pulse rather than at the moment the beam is first broken, so the display lags by the pulse width, which is under a second.

The width is the parameter that has to be justified, and the constraint runs both ways:

- A pulse shorter than one person's crossing, or shorter than the gap between that person's first and second break of the beam, lets the extra transitions through and one visitor counts two or three times.
- A pulse longer than the gap between two people walking through one after the other makes the second person arrive while the output is still high, where the trigger is inhibited, so the second visitor is not counted at all.

So the design rule is: crossing time of one person < pulse width < headway between two people. For the 555 the width comes from the two timing components alone, `t_w = 1.1 R C` with R in ohms and C in farads, and it does not depend on how the beam is crossed.

The stage also has to drive a TTL clock input. The bipolar NE555 output does not reach the rail: on a 5 V supply it sits around 3.3 V at heavy load and closer to 4 V at light load, either of which is above the 2 V V_IH of the 74LS76, and the timer sources far more current than one LS input draws. The output therefore drives pin 1 directly, with no level shifting.

Two alternatives were considered and rejected. An op-amp Schmitt trigger needs both a positive and a negative supply, and this board has a single +5 V rail. A 7414 hex Schmitt-trigger inverter would be the one-chip single-supply answer, but it was not available. The 555 won on one supply, one resistor, one capacitor, and a threshold set by its own internal comparators rather than by the logic family.

### Counting: MOD-10 from four J-K flip-flops

All eight flip-flops are wired as toggle elements. J and K are tied together and to +5 V, so with J = K = 1 the flip-flop changes state on every active clock edge.

Only U1:A receives the clock, at pin 1. The 74LS76 clocks on the falling edge, so U1:A changes on the negative transition that ends each pulse from the 555. The other three stages are clocked from the output of the stage before them, not from the clock line:

```
U1:A Q(15) -> U1:B CLK(6) -> U2:A CLK(1) -> U2:B CLK(6)
```

This is a ripple counter: the clock reaches only the first flip-flop and each output clocks the next higher stage. The four outputs form a 4-bit binary number, with U1:A as the LSB and U2:B as the MSB:

| Bit weight | 1 | 2 | 4 | 8 |
| --- | --- | --- | --- | --- |
| Output | U1:A Q(15) | U1:B Q(11) | U2:A Q(15) | U2:B Q(11) |

Four flip-flops alone give sixteen states. The digit is cut to ten by the clear inputs. R̅ (clear) on pins 3 and 8 of every flip-flop is one line, and that line is pulled low the moment the count reaches ten. At 1010 the two flip-flops that are high are Q_B (weight 2) and Q_D (weight 8), so the NAND gate U3:A watches exactly those two outputs and fires at that count.

| Count | Q_D Q_C Q_B Q_A | Clear line R̅ | Display |
| --- | --- | --- | --- |
| 0 to 9 | 0000 ... 1001 | 1, inactive | 0 to 9 |
| 10 | 1010 | 0, asserted by U3:A | cleared within two gate delays |
| 11 to 15 | never reached | | |

The preset inputs S̅ (pins 2 and 7) are tied to +5 V on all eight flip-flops, so no stage is ever preset and the only way to leave the sequence is the clear. Because the clear is asynchronous, the state 1010 exists only for the delay of the NAND and the AND gate. The clear is self-terminating: as soon as the outputs reach 0000 the NAND releases, R̅ goes high again, and counting resumes from zero.

### Carry and the tens digit

The tens digit is a second copy of the same network: U8:A, U8:B, U9:A and U9:B with the same J = K = +5 V toggle wiring, S̅ tied high, the same NAND (U3:C) watching its own Q_B and Q_D, and the same AND (U4:B) gating that detection with the reset line.

Its clock is not a second sensor. U8:A pin 1 is driven by U2:B Q, the MSB of the units digit. That output is high for counts 8 and 9 and falls when the units digit clears to 0, so the tens digit receives exactly one falling edge per ten beam breaks. The units MSB is the carry, and it is the input clock divided by ten.

The full sequence is 00 to 99. At 99 the units digit clears first and its carry advances the tens digit to 1010, where the tens digit's own NAND clears it to 0, so the counter wraps from 99 to 00 in one clock pulse.

### Decoding: 74LS47 and the gate-level decoder

Each digit's four outputs go to A, B, C and D of a 74LS47 (pins 7, 1, 2 and 6), LSB to A. The three control inputs are tied to +5 V: LT (pin 3) high keeps the decoder in normal operation, RBI (pin 5) high disables zero suppression, and BI/RBO (pin 4) high keeps the display from being blanked. With zero suppression off, both digits are always lit, so a count of 5 shows as 05 and not as 5.

The outputs QA to QG (pins 13, 12, 11, 10, 9, 15 and 14) are active-low and drive segments a to g, each through a 220 Ω resistor. With a 1.8 V LED drop and V_OL of about 0.4 V, the resistor sets the segment current at roughly 12 mA: (5 − 1.8 − 0.4) / 220 ≈ 12.7 mA.

The same decode is also worked out with gates instead of a chip, which is the part of the project that shows how a decoder is built inside. Q0 to Q3 enter as ports, each is buffered and inverted so both polarities are available, nine product-term gates build terms over those literals, and seven multi-input OR gates combine the terms into segments a to g. That is a two-level AND-OR network, a sum-of-products implementation of the segment functions, with each K-map term produced once and shared by every segment that needs it.

<img width="715" height="610" alt="decoder-gate-level" src="https://github.com/user-attachments/assets/f9fbb5ff-b7da-4b5c-b62f-eeb8a401b286" />
The drawing names each product term by the literals it combines: `Q2_NQ1_NQ0`, `NQ2_NQ0`, `Q2_NQ1`, `Q1_Q0`, `Q2_NQ0`, `Q1_NQ0`, `NQ1_NQ0`, `Q2_Q0`, `NQ2_NQ0`. Both decoders implement the same segment table, so the gate network is a drop-in replacement for the 74LS47:

| Digit | Q_D Q_C Q_B Q_A | a | b | c | d | e | f | g |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0000 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0001 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 0010 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 0011 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0100 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 0101 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 6 | 0110 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 7 | 0111 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 1000 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 9 | 1001 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |
| 10 to 15 | not used | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### Display

Both displays are common anode, so the common pin goes to +5 V and the decoder sinks the segment current. The decoder output is open-collector, which is exactly what a common-anode display wants: the resistor in each segment line sets the current, and the chip only has to pull the line down.

### Reset

The clear line is not driven by the NAND alone. U4:A ANDs the NAND output with a second signal, the reset node, and its output drives R̅ on all four flip-flops of the digit:

```
R̅ (units) = NAND(Q_B, Q_D) AND reset node
```

| Q_B | Q_D | NAND | Reset node | R̅ | Effect |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 1 | 1 | counting, clear inactive |
| 0 | 1 | 1 | 1 | 1 | counting |
| 1 | 0 | 1 | 1 | 1 | counting |
| 1 | 1 | 0 | 1 | 0 | clear asserted, this is count 10, so the digit is MOD-10 |
| x | x | x | 0 | 0 | manual reset, the digit is forced to 0000 |

The reset node is R15, 10 kΩ to +5 V, with a push button to ground. It is normally high, so the automatic MOD-10 clear stays enabled all the time. Pressing the button pulls the node low, which forces R̅ low on both digits at once, so one button clears the whole display to 00. The same node feeds U4:A pin 2 and U4:B pin 4, which is why the two digits reset together.
