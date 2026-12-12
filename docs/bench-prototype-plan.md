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
- Use an external certified AC/DC supply. The beginner-built portion operates on low-voltage DC only.
- Use a 24 V actuator supply, separate regulated logic power, fused wiring, and an emergency-stop circuit.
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
 External 24 V / 5 A AC-DC supply
                  |
               Main fuse
                  |
          +-------+---------+
          |                 |
     Logic branch       K1 motion-enable relay
          |                 |
    24 V -> 12 V buck       +---- 24 V -> TMC2209 -> aiming stepper
          |                 |
    Arduino UNO R4          +---- 24 V -> future torso driver/actuator
          |                 |
    Sensors and controls    +---- 24 V -> 12 V buck
                                      |
                                 MOSFET switch
                                      |
                                 Electromagnet
```

The E-stop removes actuator and magnet power while leaving logic powered for diagnostics. Releasing the E-stop does not automatically resume motion. The bench circuit is not a certified commercial safety system.

## 5. Budget and bill of materials

Prices are estimates in USD, not live quotations. Taxes and shipping can push the total above the target. Buy the initial control and sensing parts first; defer torso and spring hardware until the mechanical layout is ready.

### Initial electronics and aiming purchase

| Subsystem | Recommendation | Estimated cost |
| --- | --- | ---: |
| External power | [Mean Well GST120A24-R7B](https://www.jameco.com/z/GST120A24-R7B-MEAN-WELL-24-Volt-5-Amp-120-Watt-3-Wire-Regulated-Switching-Table-Top-Power-Supply-DIN4-Plug-Level-VI_2223611.html), 24 V / 5 A, plus the correct grounded AC cord | $50 |
| Controller | [Arduino UNO R4 Minima](https://docs.arduino.cc/hardware/uno-r4-minima) | $20 |
| Aim motor | NEMA 17, 1.8 degrees, approximately 40-45 N cm and 1.5 A/phase | $15 |
| Aim driver | TMC2209 STEP/DIR module; the [driver IC](https://www.analog.com/en/products/tmc2209.html) supports up to 2 A RMS with suitable cooling | $12 |
| Aim reduction | GT2 belt and pulleys, approximately 4:1 | $20 |
| Logic converter | [Pololu D24V22F12](https://www.pololu.com/product/2855), 24 V to regulated 12 V | $28 |
| Coil converter | Second D24V22F12 to isolate coil noise from logic | $28 |
| Gripper | 12 V DC holding electromagnet, approximately 10-20 N class; final selection requires a pull test through the actual ball shell | $12 |
| Coil switching | IRLZ44N-class logic-level MOSFET module or discrete equivalent, gate pull-down, and flyback suppression | $8 |
| Coil diagnostics | INA219-based current/voltage sensor | $10 |
| Scoring | Two [Adafruit 5 mm IR break-beam pairs](https://www.adafruit.com/product/2168), one required and one spare or direction-check channel | $8 |
| Switches | Four NC limit switches and one ball-seat switch | $15 |
| Controls | Self-centering joystick for aim/extension and separate release button | $10 |
| Safety/protection | Latching 22 mm E-stop, 24 V DC motion relay and socket, main switch, fuse holders, fuses, and strain relief | $45 |
| Wiring | Terminal blocks, 18-22 AWG power wire, signal wire, connectors, perfboard, 1000 uF and 470 uF capacitors | $50 |
| **Initial subtotal** | Before tax and shipping | **Approximately $331** |

### Deferred purchase allowance

| Item | Allowance |
| --- | ---: |
| Second NEMA 17 and TMC2209 for torso positioning | $27 |
| T8 lead screw, nut, coupling, bearings, and short linear guide | $50 |
| Spring linkage, ball-cup material, fasteners, and 3D-printing material | $45 |
| Shipping, replacement connectors, and miscellaneous omissions | $40 |
| **Approximate total project allowance** | **$493 before tax** |

If prices exceed the allowance, defer optional spares and second-stage hardware rather than substituting unverified power-safety parts. Do not purchase an oscilloscope from this budget unless later testing demonstrates a need.

## 6. Power wiring

All power wiring is low-voltage DC. Use a star-ground arrangement: motor and coil currents must not return through the Arduino logic ground path.

| Connection | Required wiring |
| --- | --- |
| External supply | 24 V to main fuse F1, 5 A, then to `+24_IN`; supply 0 V to `0V_BUS` |
| Logic branch | `+24_IN` through F2, 1 A, to buck converter 1 input; converter ground to `0V_BUS` |
| Logic output | Buck 1 regulated 12 V to Arduino VIN and GND. The [UNO R4 Minima documentation](https://docs.arduino.cc/tutorials/uno-r4-minima/cheat-sheet) permits 6-24 V on VIN. |
| Motion relay contacts | K1 COM to `+24_IN`; K1 NO becomes `+24_MOTION` |
| Relay coil | 24 V DC coil controlled by the E-stop NC contact; place a 1N4007 flyback diode across the coil, stripe toward positive |
| Relay rating | Contacts rated for at least 10 A at 24 V DC, not merely 10 A at AC mains voltage |
| Stepper power | `+24_MOTION` and `0V_BUS` to each TMC2209 VM/GND input |
| Coil branch | `+24_MOTION` to buck converter 2 input; regulated 12 V output becomes `+12_COIL` |
| Bulk capacitance | 1000 uF, 35 V minimum and preferably 50 V, across the stepper 24 V input; 470 uF/25 V across `+12_COIL` |
| E-stop status | Second NC contact between Arduino D5 and GND |

Use approximately 18 AWG for the main 24 V wiring and 22 AWG for motor and coil branches. Signal wiring can be 24-26 AWG. Place the main fuse close to the supply input. Use screw terminals, soldered joints, or properly rated connectors for power wiring, not a solderless breadboard.

The relay allows the E-stop contact to switch relay-coil current rather than the full motor load. Pressing the E-stop removes motion and magnet power. The Arduino remains powered so it can report the fault.

## 7. Arduino allocation

| Arduino pin | Function | Electrical connection |
| --- | --- | --- |
| D0 | Electromagnet MOSFET output | Through 100 ohm gate resistor; 10 kohm gate-to-source pull-down |
| D1 | Spare | Reserved |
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
| D13 | Spare | Reserved for future spring-latch actuator |
| A0 | Torso lower limit | NC switch to GND |
| A1 | Torso upper limit | NC switch to GND |
| A2 | Joystick X | Analog aim command |
| A3 | Joystick Y | Analog extension command |
| SDA/SCL | INA219 | Marked I2C pins |
| 5 V/GND | Logic peripherals | TMC VIO, INA219, break-beam sensors, and joystick |

The limit-switch arrangement is fail-safe: triggering a switch or breaking its wire produces the fault-level input. The driver-enable pull-up keeps both drivers disabled while the Arduino is reset or unpowered.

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

### Stage 1: Power distribution

- Leave motors, controller, coil, and actuators disconnected.
- Inspect polarity, fuse ratings, grounding, and connector strain relief.
- Check for shorts with power removed.
- Apply 24 V and verify buck 1 output before connecting the Arduino.
- Verify buck 2 separately after the motion relay is tested.

### Stage 2: Logic and sensors

- Power the Arduino and confirm USB programming/serial communication.
- Test release button, joystick, ball-present switch, limit inputs, scoring beam, and INA219.
- Confirm the drivers remain disabled during reset and boot.

### Stage 3: E-stop

- Confirm K1 removes `+24_MOTION` when the E-stop is pressed.
- Confirm Arduino logic remains alive and reports the fault.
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

- Use only the external certified AC/DC supply for mains conversion. Do not build a beginner mains-wiring section inside the fixture.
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

1. Select the spring rate, preload adjustment range, stroke, and latch mechanism.
2. Define the release actuator and its connection to the reserved D13 output.
3. Establish release height, launch angle, torso stroke, and aiming travel limits.
4. Validate torso lead-screw force, speed, stroke, and mechanical stops.
5. Produce the final schematic using the exact purchased module pinouts.
6. Implement and test the firmware state machine and fault handling.
7. Calibrate coil-current thresholds, scoring-window timing, homing, and release timing from measurements.
8. Reassess the budget after live prices and shipping are known.

The next useful artifacts are a measured ball specification, a dimensioned linkage sketch, and the exact vendor/model list for the purchased electronics.