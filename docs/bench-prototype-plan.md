# Mechabasketball bench prototype plan

Status: planning baseline; hardware validation has not yet been recorded

Date: 2026-12-12

This document records the agreed electronics and assembly plan for a low-voltage bench prototype. The product requirements remain in [README.md](../README.md). This prototype is a development fixture, not a certified or production-ready arcade machine.

## 1. Objectives and confirmed decisions

The immediate objective is to prove the physical free-throw mechanism and its control electronics before building a cabinet or automatic ball-return system.

Confirmed decisions:

- Build a bench prototype rather than the complete cabinet.
- Use one fixed foos man, one basket, one active ball, and one player position.
- Preserve common US regulation basketball geometry at a 1:9 scale wherever practical.
- Use a 1-1/16 inch (1.0625 inch, approximately 27 mm) ball and a 2 inch rim inside diameter.
- Use external certified AC/DC supplies. The beginner-built portion operates on low-voltage DC only.
- Use a 24 V actuator supply, separate regulated logic power, fused wiring, and an emergency-stop circuit.
- Use the on-hand Raspberry Pi 3 Model B v1.2 as the supervisory controller for the game session, UI, logging, configuration, and control-by-wire interface.
- Use the on-hand Arduino Nano Every (ABX00028) as the real-time controller for stepping, sensors, release timing, and local interlocks.
- Connect the Pi and Arduino through USB serial. Do not connect 5 V Arduino signals directly to the Pi's 3.3 V GPIO.
- Target an electronics and prototype budget below $500 before tax, with purchases staged to limit risk.
- Use manual ball retrieval. Automatic ball return is deferred.
- Use a visible, adjustable spring-assisted shooting linkage to supply shot energy.
- Use stepper-driven aiming and, provisionally, stepper-driven torso positioning.
- Use an electromagnet for ball grip and release.
- Keep the shot physically determined by aim, extension, release timing, spring/linkage behavior, and ball flight. No software-selected outcomes or post-release guidance.

Available tools include a multimeter, soldering equipment, hand tools, and access to a 3D printer. An oscilloscope is not required for initial assembly. An adjustable bench supply is useful but not mandatory if the checks in this plan are followed.

## 2. Scaled geometry

Treating the 2 inch basket dimension as the rim inside diameter gives a scale of 2/18 = 1/9.

| Feature | Common full-size reference | Prototype dimension |
| --- | ---: | ---: |
| Rim inside diameter | 18 in | 2 in |
| Ball diameter | Approximately 9.5 in | 1.0625 in |
| Rim height above playing surface | 10 ft | 13.33 in |
| Rim-center setback from backboard | 15 in | 1.67 in |
| Free-throw line from backboard | 15 ft | 20 in |
| Free-throw line to rim center | Approximately 13 ft 9 in | 18.33 in |
| Free-throw lane width | 16 ft | 21.33 in |

The ball-to-rim ratio is close to full-size basketball: the ball occupies approximately 53% of the rim diameter. This is a sound starting point for realistic shot geometry.

A fully scaled half court would be approximately 62.7 by 66.7 inches and is not a practical bench fixture. The prototype should preserve the free-throw geometry above while omitting the rest of the court.

### Aiming implication

The diametral ball/rim clearance is:

```text
2.000 - 1.0625 = 0.9375 in
```

Ignoring rebound shots, the ball center therefore has approximately +/-0.469 inch of lateral tolerance at the rim. At a distance of 18.33 inches, this corresponds to approximately +/-1.46 degrees of angular tolerance.

A 4:1 aiming reduction and 16 microsteps produce:

```text
200 full steps/rev * 4 * 16 = 12,800 commanded positions/rev
360 / 12,800 = 0.028 degrees/commanded position
```

This is command resolution, not guaranteed physical accuracy. Belt compliance, backlash, stepper error, and structural flex must be measured. A direct-drive hobby servo is not the preferred initial aiming actuator.

### Shot-energy implication

An illustrative calculation assumes:

- 9.33 inch release height
- 50 degree launch angle
- 18.33 inch horizontal distance
- 80 g ball

Those assumptions give a launch speed of approximately 2.4 m/s and ball kinetic energy of approximately 0.23 J. The actual ball has not yet been selected or weighed, so these are not final design values.

A small linear actuator or servo is suitable for positioning the mechanism but should not be expected to accelerate the ball directly to launch speed. The shooting linkage will use a spring to supply the short-duration shot energy.

## 3. Mechanical architecture

### Aiming assembly

- NEMA 17 stepper with a 4:1 GT2 belt reduction.
- Rotation about a substantially vertical axis.
- Two NC end/limit switches establish bounded travel and repeatable homing.
- Basket-facing zero is derived from the calibrated home/reference procedure, not assumed from power-up position.
- Mechanical stops supplement, but do not replace, software limits.

### Torso assembly

Provisional design:

- Second NEMA 17 stepper and TMC2209 driver.
- T8 lead screw, nut, coupling, bearings, and a short linear guide.
- 0 represents fully retracted; 1 represents the configured safe maximum extension.
- Upper and lower NC limit switches.
- The torso positions and/or cocks the shooting linkage. It is not expected to launch the ball through direct linear motion alone.

Final lead-screw force, speed, stroke, and buckling checks depend on the linkage layout and must be completed before purchasing the torso hardware.

### Spring-assisted shooting linkage

The linkage must:

- Be visible as part of the physical shooting mechanism.
- Provide adjustable preload without requiring disassembly.
- Have positive mechanical stops and a guarded spring path.
- Avoid unintended release when power is removed or the E-stop is pressed.
- Permit repeatable release timing.
- Allow the ball to become a free projectile after leaving the cup or linkage.
- Start testing at the lowest practical preload.

The spring rate, preload range, stroke, arm geometry, and latch actuator remain open until ball mass and core geometry are known.

### Ball handling

- The player retrieves the ball manually after each shot.
- Initial tests use an operator-loaded ball with motion power disabled.
- A ball-seat switch detects a ball at the gripper.
- A catch tray and guard contain dropped or missed balls.
- E-stop or power loss may de-energize the electromagnet and drop the ball; the catch arrangement must make this safe.

## 4. Electrical architecture

```text
 Raspberry Pi 3 Model B v1.2          External 24 V / 5 A AC-DC supply
 UI, session, logs, configuration                  |
 control-by-wire interface                      Main fuse
          |                                          |
          | USB serial and logic power          K1 motion-enable relay
          |                                          |
 Arduino Nano Every (ABX00028)                       +---- 24 V -> TMC2209 -> aiming stepper
 real-time motion and interlocks                    |
          |                                          +---- 24 V -> future torso driver/actuator
     Sensors, joystick, and controls                 |
          |                                          +---- 24 V -> 12 V buck
          |                                                           |
          +---- Arduino GND to 0V_BUS                          MOSFET switch
                                                                       |
                                                                  Electromagnet
```

The baseline uses two external supplies: the 24 V motion supply and a conventional 5 V / 2.5 A micro-USB supply for the Pi. The Pi powers the Nano Every through the USB data cable. This is simpler and safer for initial bring-up than integrating a new 5 V high-current regulator.

If a single 24 V input is desired later, a [Pololu D24V50F5](https://www.pololu.com/product/2851) 5 V / 5 A regulator is a candidate for powering the Pi. That option requires short, suitably sized power wiring and verification that the Pi does not report undervoltage; it is not part of the initial baseline.

The Pi must not generate STEP/DIR pulses or implement safety interlocks under Linux. The Nano Every continues to enforce local motion and release interlocks. The E-stop removes actuator and magnet power while leaving both controllers powered for diagnostics. Releasing the E-stop does not automatically resume motion. The bench circuit is not a certified commercial safety system.

## 5. Budget and bill of materials

Prices are estimates in USD, not live quotations. Taxes and shipping can push the total above the target. Buy the initial control and sensing parts first; defer torso and spring hardware until the mechanical layout is ready.

### Initial electronics and aiming purchase

| Subsystem | Recommendation | Estimated cost |
| --- | --- | ---: |
| External power | [Mean Well GST120A24-R7B](https://www.jameco.com/z/GST120A24-R7B-MEAN-WELL-24-Volt-5-Amp-120-Watt-3-Wire-Regulated-Switching-Table-Top-Power-Supply-DIN4-Plug-Level-VI_2223611.html), 24 V / 5 A, plus the correct grounded AC cord | $50 |
| Controllers | On-hand [Raspberry Pi 3 Model B](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/) and [Arduino Nano Every (ABX00028)](https://docs.arduino.cc/resources/datasheets/ABX00028-datasheet.pdf) | $0 |
| Pi power | 5 V / 2.5 A micro-USB supply, if one is not already available | $10 |
| Aim motor | NEMA 17, 1.8 degrees, approximately 40-45 N cm and 1.5 A/phase | $15 |
| Aim driver | TMC2209 STEP/DIR module; the [driver IC](https://www.analog.com/en/products/tmc2209.html) supports up to 2 A RMS with suitable cooling | $12 |
| Aim reduction | GT2 belt and pulleys, approximately 4:1 | $20 |
| Coil converter | [Pololu D24V22F12](https://www.pololu.com/product/2855), 24 V to regulated 12 V | $28 |
| Gripper | 12 V DC holding electromagnet, approximately 10-20 N class; final selection requires a pull test through the actual ball shell | $12 |
| Coil switching | IRLZ44N-class logic-level MOSFET module or discrete equivalent, gate pull-down, and flyback suppression | $8 |
| Coil diagnostics | INA219-based current/voltage sensor | $10 |
| Scoring | Two [Adafruit 5 mm IR break-beam pairs](https://www.adafruit.com/product/2168), one required and one spare or direction-check channel | $8 |
| Switches | Four NC limit switches and one ball-seat switch | $15 |
| Controls | Self-centering joystick for aim/extension and separate release button | $10 |
| Safety/protection | Latching 22 mm E-stop, 24 V DC motion relay and socket, main switch, fuse holders, fuses, and strain relief | $45 |
| Wiring | Terminal blocks, 18-22 AWG power wire, signal wire, connectors, perfboard, 1000 uF and 470 uF capacitors | $50 |
| **Initial subtotal** | Before tax and shipping | **Approximately $293** |

### Deferred purchase allowance

| Item | Allowance |
| --- | ---: |
| Second NEMA 17 and TMC2209 for torso positioning | $27 |
| T8 lead screw, nut, coupling, bearings, and short linear guide | $50 |
| Spring linkage, ball-cup material, fasteners, and 3D-printing material | $45 |
| Shipping, replacement connectors, and miscellaneous omissions | $40 |
| **Approximate total project allowance** | **$455 before tax** |

If prices exceed the allowance, defer optional spares and second-stage hardware rather than substituting unverified power-safety parts. Do not purchase an oscilloscope from this budget unless later testing demonstrates a need. Replacing the separate Pi supply with the optional integrated D24V50F5 regulator would add approximately $30-35, bringing the estimated total to $485-490 before tax.

## 6. Power wiring

All power wiring is low-voltage DC. The baseline uses two external supplies: 24 V for motion and 5 V for the Pi. Use a star-ground arrangement: motor and coil currents must not return through the Pi, Arduino, or USB ground path.

| Connection | Required wiring |
| --- | --- |
| External motion supply | 24 V to main fuse F1, 5 A, then to `+24_IN`; supply 0 V to `0V_BUS` |
| Pi logic supply | Separate 5 V / 2.5 A micro-USB supply to the Pi; use a suitable cable and confirm that the Pi does not report undervoltage |
| Controller link | USB data cable between the Pi and Nano Every; the Pi powers the Nano Every through USB |
| Logic reference | Arduino GND to the `0V_BUS` star point; the Pi ground references this through USB |
| Motion relay contacts | K1 COM to `+24_IN`; K1 NO becomes `+24_MOTION` |
| Relay coil | 24 V DC coil controlled by the E-stop NC contact; place a 1N4007 flyback diode across the coil, stripe toward positive |
| Relay rating | Contacts rated for at least 10 A at 24 V DC, not merely 10 A at AC mains voltage |
| Stepper power | `+24_MOTION` and `0V_BUS` to each TMC2209 VM/GND input |
| Coil branch | `+24_MOTION` to buck converter 2 input; regulated 12 V output becomes `+12_COIL` |
| Bulk capacitance | 1000 uF, 35 V minimum and preferably 50 V, across the stepper 24 V input; 470 uF/25 V across `+12_COIL` |
| E-stop status | Second NC contact between Arduino D5 and GND |

Use approximately 18 AWG for the main 24 V wiring and 22 AWG for motor and coil branches. Signal wiring can be 24-26 AWG. Place the main fuse close to the supply input. Use screw terminals, soldered joints, or properly rated connectors for power wiring, not a solderless breadboard.

The relay allows the E-stop contact to switch relay-coil current rather than the full motor load. Pressing the E-stop removes motion and magnet power while the Pi and Arduino remain powered. Releasing the E-stop does not automatically resume motion.

If the Pi or Arduino is unpowered, the driver-enable pull-up disables both stepper drivers and the MOSFET gate pull-down keeps the electromagnet off. The 24 V motion supply must still be treated as live whenever K1 is enabled.

## 7. Controller connections and responsibilities

### Raspberry Pi and Arduino link

Connect the Pi to the Nano Every with a USB data cable, not a charge-only cable. This single connection carries USB serial and powers the Nano Every. Keep D0/RX and D1/TX available for that serial link.

Do not use direct Pi GPIO connections in the baseline. The Pi GPIO is 3.3 V and is not 5 V tolerant. Any later direct UART, I2C, or other GPIO interface to the 5 V Arduino requires appropriate level shifting and a separate wiring review.

### Arduino Nano Every allocation

| Arduino pin | Function | Electrical connection |
| --- | --- | --- |
| D0/RX | Pi USB serial | Reserved for USB serial |
| D1/TX | Pi USB serial | Reserved for USB serial |
| D2 | Release button | Button to GND; `INPUT_PULLUP`, pressed = LOW |
| D3 | Scoring break-beam receiver | Receiver output; interrupt-capable input |
| D4 | Ball-present switch | Switch to GND; closed when the ball is seated |
| D5 | E-stop status | NC contact to GND; normal = LOW, pressed or broken wire = HIGH |
| D6 | Aim STEP | Aim TMC2209 STEP |
| D7 | Aim DIR | Aim TMC2209 DIR |
| D8 | Torso STEP | Second TMC2209 STEP; initially disconnected |
| D9 | Torso DIR | Second TMC2209 DIR |
| D10 | Shared driver enable | TMC2209 EN/ENN; active LOW with 10 kohm pull-up to 5 V |
| D11 | Aim left/end limit | NC switch to GND |
| D12 | Aim right/end limit | NC switch to GND |
| D13 | Electromagnet MOSFET output | Through 100 ohm gate resistor; 10 kohm gate-to-source pull-down |
| A0 | Torso lower limit | NC switch to GND |
| A1 | Torso upper limit | NC switch to GND |
| A2 | Joystick X | Analog aim command |
| A3 | Joystick Y | Analog extension command |
| A4/SDA | INA219 data | I2C SDA |
| A5/SCL | INA219 clock | I2C SCL |
| 5 V/GND | Logic peripherals | TMC VIO, INA219, break-beam sensors, and joystick |

D13 also drives the Nano Every onboard LED, which may mirror the coil command during development. The external gate pull-down holds the MOSFET off while the pin is high impedance. K1 independently removes coil power whenever the E-stop is pressed.

The limit-switch arrangement is fail-safe: triggering a switch or breaking its wire produces the fault-level input. The driver-enable pull-up keeps both drivers disabled while the Arduino is reset or unpowered.

### Responsibility split

| Controller | Responsibilities | Explicit non-responsibilities |
| --- | --- | --- |
| Raspberry Pi | Game session, attempts and display state, player-facing status, configuration, logging, timestamps, USB command protocol, target-addressable control-by-wire interface, and future multi-foos expansion | STEP/DIR generation, direct motor/coil power control, E-stop handling, and any safety function that must remain deterministic when Linux stalls |
| Arduino Nano Every | Real-time stepping and homing, joystick and sensor sampling, score-event capture, electromagnet timing, release interlocks, fault latching, and controlled stop on stale Pi communication | Long-term data storage, player UI, and future multi-foos coordination |
| Hardwired bench circuit | Fuses, E-stop relay, removal of motion power, and default-disabled driver/MOSFET states | Game logic and shot outcomes |

The Arduino must treat Pi commands as requests, not permission to bypass local interlocks. Loss of the Pi or USB link causes a controlled stop and prevents new shots. Low-level Arduino tests can still be performed from a development computer over USB.

## 8. Stepper-driver wiring

For each TMC2209 module:

- VM: `+24_MOTION`
- Power GND: `0V_BUS`
- VIO: Arduino 5 V
- Logic GND: Arduino GND
- STEP/DIR: Assigned Arduino outputs
- EN/ENN: D10
- Motor outputs: One stepper coil per output pair

Identify motor coil pairs with a multimeter rather than relying on wire colors. Set 16 microsteps initially, following the specific module vendor's MS1/MS2 instructions, and configure the firmware to match.

Start with a 1.0-1.2 A/phase setting for a 1.5 A-rated motor. Current-setting procedures and sense-resistor values differ between modules; do not copy a Vref value from a different board.

Never connect or disconnect a stepper while VM is powered.

## 9. Electromagnet and current sensing

```text
+12_COIL
   |
 INA219 VIN+
 INA219 VIN-
   |
   +---- Electromagnet +
   |
   +----|<|---- Electromagnet -
   |   1N4007       |
   |                +---- MOSFET drain
   |
   |                MOSFET source ---- 0V_BUS
```

The diode stripe faces electromagnet positive. The INA219 measures high-side current and communicates over I2C; power the breakout from Arduino 5 V and GND. See the [INA219 wiring guide](https://learn.adafruit.com/adafruit-ina219-current-sensor-breakout/wiring).

Before selecting the magnet:

1. Measure its coil resistance.
2. Calculate coil current as 12 V divided by measured resistance.
3. Keep the initial design below approximately 1 A unless the converter and driver are re-evaluated.
4. Measure holding force through the actual plastic shell and core air gap. Do not rely on the bare-metal nameplate rating.
5. Measure release timing and coil temperature.

The 1N4007 is suitable for initial functional testing. If slow current decay causes inconsistent release timing, replace it with a properly designed faster clamp.

## 10. Controls and firmware behavior

### Player controls

- Joystick X: bounded aiming velocity with a center deadband.
- Joystick Y: normalized torso extension command.
- Release button: one edge-triggered shot request; holding it cannot create repeated shots.

The internal operations remain consistent with the product definition:

- `aim(target_id, angular_velocity_rad_s)`
- `set_extension(target_id, position_normalized)`
- `release(target_id)`

The first prototype target is `foosman_0`. These operations are logical contracts, not a requirement for a particular network or fieldbus.

### State machine

```text
BOOT
  -> SELF_TEST
  -> HOME_AXES
  -> WAIT_FOR_BALL
  -> READY
  -> SHOT_ACTIVE
  -> RESULT
  -> WAIT_FOR_BALL
```

Any state can transition to `FAULT`.

Required behavior:

- Drivers remain disabled until self-test and homing complete.
- Release is accepted only when both axes are homed, the ball-present switch is active, coil current is within its calibrated range, and no fault is latched.
- On release, latch the attempt identifier, disable further aiming, record release time, and execute the calibrated spring-latch/magnet-release sequence.
- Accept at most one score event during a configurable scoring window.
- After the result, wait for ball removal and the next ball-present condition rather than starting another shot automatically.
- E-stop, limit-switch disagreement, homing failure, abnormal coil current, or stale commands disable motion and require an explicit reset and rehome.
- Resetting a fault does not bypass homing or interlocks.

The scoring beam belongs inside an opaque chute below the basket so rim contact and unrelated ball movement cannot directly trigger it.

## 11. Assembly and verification sequence

### Stage 1: Power and controller links

- Leave motors, coil, and actuators disconnected during initial power checks.
- Inspect polarity, fuse ratings, grounding, and connector strain relief.
- Check for shorts with power removed.
- Apply 24 V and verify the coil buck output with K1 disabled and enabled as appropriate; keep the coil itself disconnected.
- Verify the separate Pi 5 V supply and confirm that the Pi does not report undervoltage.
- Connect the Pi and Nano Every with a USB data cable and confirm USB serial communication before connecting motion hardware.

### Stage 2: Logic and sensors

- Power the Nano Every from the Pi USB connection and confirm serial communication in both directions.
- Test release button, joystick, ball-present switch, limit inputs, scoring beam, and INA219.
- Confirm the drivers remain disabled during reset and boot.
- Confirm that loss of the Pi/USB link produces a controlled stop and prevents new shots.

### Stage 3: E-stop

- Confirm K1 removes `+24_MOTION` when the E-stop is pressed.
- Confirm the Pi and Nano Every remain powered and that the fault is reported over USB.
- Confirm releasing the E-stop does not re-enable motion.
- Confirm reset requires the defined fault-reset and homing sequence.

### Stage 4: Aiming

- Connect only the aim motor, with the belt removed.
- Verify coil pairs, motor direction, current setting, and enable behavior.
- Test both limit switches at low speed.
- Install the 4:1 reduction and repeat testing.
- Home the axis and measure repeatability and backlash before attempting shots.

### Stage 5: Gripper

- Test the electromagnet without a ball.
- Record coil current, voltage, temperature, and release timing.
- Test with the actual ball and measure retention at the real shell/core air gap.
- Verify that aiming and torso motion do not cause unintended release.
- Confirm power loss drops the ball only into the catch arrangement.

### Stage 6: Torso

- Add the second driver and torso mechanics without the spring installed.
- Verify both endpoint switches, travel, direction, and stall/fault behavior.
- Check lead-screw force, speed, alignment, and structural stiffness.

### Stage 7: Spring linkage and shooting

- Install the spring linkage at minimum preload with the guard and catch tray in place.
- Use eye protection and keep hands and faces out of the ball and spring paths.
- Increase preload gradually while recording release height, launch angle, distance, and repeatability.
- Test made shots, missed shots, score-sensor rejection, release lockout, and fault recovery.
- Do not leave a cocked spring unattended.

## 12. Safety constraints for this prototype

- Use only external certified AC/DC supplies for mains conversion. Do not build a beginner mains-wiring section inside the fixture.
- Never apply 5 V to a Raspberry Pi GPIO pin. The baseline avoids direct Pi GPIO signals by using USB serial to the Nano Every; any later GPIO interface requires level shifting and review.
- A 24 V, 5 A supply can still deliver damaging short-circuit current. Keep the fuse close to the source, insulate exposed terminals, and remove power before rewiring.
- Remove or mechanically restrain spring energy before servicing the linkage.
- Treat the spring path, ball path, and return/catch area as pinch and projectile hazards.
- Do not use a solderless breadboard for motor or electromagnet power.
- Do not connect or disconnect stepper motors with driver power applied.
- Do not leave the electromagnet energized beyond its measured thermal/duty capability.
- The bench E-stop is not a certified safety function and is not sufficient for paid public operation.
- Commercial deployment still requires the risk assessment, guarding, electrical compliance, reliability testing, and validation described in README.md.

## 13. Open inputs and next design tasks

Required measurements:

1. Assembled ball mass.
2. Actual ball outside diameter and roundness.
3. Ferrous-core material and diameter.
4. Plastic-shell thickness and concentricity.
5. Magnet holding force through the actual shell/core air gap.

Remaining design tasks:

1. Confirm the on-hand board markings and headers, Pi power supply, microSD card, and USB data cable.
2. Select the spring rate, preload adjustment range, stroke, and latch mechanism.
3. Define the release actuator and assign a suitable Nano Every output after the final pin audit; D13 is now allocated to the electromagnet.
4. Establish release height, launch angle, torso stroke, and aiming travel limits.
5. Validate torso lead-screw force, speed, stroke, and mechanical stops.
6. Implement the Pi supervisory service, Arduino real-time firmware, USB command protocol, and stale-link handling.
7. Produce the final schematic using the exact module pinouts and the Nano Every pin allocation.
8. Calibrate coil-current thresholds, scoring-window timing, homing, and release timing from measurements.
9. Decide whether to retain the separate Pi supply or integrate the optional D24V50F5 regulator after initial bring-up.
10. Reassess the budget after live prices and shipping are known.

The next useful artifacts are a measured ball specification, a dimensioned linkage sketch, a confirmed inventory of the on-hand boards and cables, and the exact vendor/model list for the remaining electronics.