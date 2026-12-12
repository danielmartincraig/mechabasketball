# mechabasketball

## Product definition

Mechabasketball is a physical, single-player arcade game inspired by basketball, foosball, and pinball. The first release is a one-basket, half-court free-throw game with one miniature basketball player, called a foos man, fixed in front of the basket.

The player aims by rotating the foos man, extends its pop-up midsection to simulate a jump, and releases a plastic ball with a ferrous core from a magnetic grip. The ball then travels through free physical flight; its outcome is determined by the shot mechanics and its interaction with the basket, rim, backboard, and net. The game shall not substitute a screen-based animation or predetermined result for the physical shot.

A computerized control-by-wire system shall translate player inputs into actuator commands and use sensor feedback to manage aiming, torso extension, ball grip and release, scoring, ball return, and fault handling. The control interface shall preserve a path to additional foos men and passing in a later version without requiring those capabilities in the first release.

The commercial objective is a safe, durable, understandable game that rewards repeatable player skill and can be operated and maintained in a public arcade environment.

## Requirement punnett square

Please reference the following requirement punnett square where the square's inner values are broken out into sections below:

|                                              | Broad scope       | Narrow scope        |
| -------------------------------------------- | ----------------- | ------------------- |
| Soft requirement (Open to agent discretion)  | Section I         | Section II          |
| Firm requirement                             | Section III       | Section IV          |

Interpretation:

- **Broad scope** describes capabilities and outcomes. **Narrow scope** pins down specific, testable details.
- **Soft requirements** leave room for design judgment, provided the commercial outcome is achieved. **Firm requirements** are binding.
- "Shall" marks a firm requirement. "Should" marks a soft requirement.
- Unless explicitly marked **post-GA**, every item in this document is required before the product is offered to paying customers. Post-GA items are still part of commercial readiness but may follow the first paid release.
- Section IV contains exact contracts and defaults. Where a number is a configurable default, it must be server-side configuration, not a value the client can override.

# Section I (broadly scoped soft requirements)

These requirements describe the product experience. Layout, visual styling, component structure, and copy may vary, but the resulting experience should satisfy the intent.

- The game should be understandable at a glance: a new player should be able to identify the basket, foos man, available controls, and current readiness state without staff assistance.
- Aiming, jumping, and release should feel mechanically connected and responsive even though player inputs are electronically mediated. Control latency and unexpected motion should not be noticeable during normal play.
- Shot outcomes should reward player skill. Rotation, extension, and release timing should have understandable effects, while identical calibrated shot conditions should produce consistent results.
- The foos man's rotation, pop-up motion, magnetic grip, and ball release should be visible enough to create the theatrical character of a mechanical arcade game.
- Geometric control should make rotation predictable throughout the permitted aiming range, including near the calibrated zero direction and mechanical limits. Players should not experience angle-wrap jumps or unexpected reversals.
- A complete game should be short, readable, and easy to restart. Made shots, missed shots, remaining attempts, ball-return delays, and machine faults should be distinguishable.
- The cabinet should support routine operation without tools or staff intervention. Calibration, jam clearing, and maintenance should be straightforward for a trained operator.
- The control architecture should allow future foos men and passing actions to be added without redefining the meaning of existing player controls. This extensibility should not add visible complexity to the first-release game.

# Section II (narrowly scoped soft requirements)

These are specific presentation requirements. Exact styling remains open, but the named elements and behaviors should be present.

| Element | Required presentation or behavior |
| --- | --- |
| Half-court playfield | A physical free-throw area with one basket, backboard, rim, net, and a fixed foos-man position. Court markings should make the shooting location and direction legible. |
| Foos man | One miniature player with a stationary base, a rotating upper assembly, and an extendable pop-up midsection. Its silhouette should clearly suggest aiming and jumping. |
| Player controls | Distinct, labeled controls for rotation, torso extension, and ball release. Their physical form may vary, but their functions should not depend on a touchscreen menu during a shot. |
| Ball and grip | One regulation-in-spirit plastic game ball with a ferrous core, presented to a magnetic gripper for each attempt. The ball should remain visibly separate from the basket and return equipment after release. |
| Shot feedback | A visible or audible indication of ball readiness, release acceptance, made basket, missed shot, and fault state. Made-shot feedback should be distinguishable from a ball merely passing near the basket. |
| Game status | The current attempt count and shots remaining should be available during a game. Attract-mode and start instructions should be visible when no game is active. |
| Ball return | A guarded return path that delivers the ball back to the gripper without requiring the player to reach into the playfield or mechanism. |
| Operator interface | A service-only interface for self-test results, calibration, configuration, fault codes, and resettable operating counters. It should not expose calibration controls to players. |

# Section III (broadly scoped firm requirements)

These are binding capabilities. Implementation choices may vary only where they do not weaken the requirement.

## Game mechanics

- The first release shall provide exactly one player position, one basket, one active ball, and one foos man. The foos man's base shall remain fixed during play.
- The player shall be able to rotate the foos man about a substantially vertical axis to aim within a calibrated, mechanically bounded range.
- The player shall be able to command the foos man's pop-up midsection independently of ball release. Extension shall simulate a jump and contribute to the physical shooting motion.
- The foos man or its attached shooting assembly shall magnetically grip the ball before a shot, retain it during permitted aiming and extension movements, and release it in response to an accepted release command.
- After release, the ball shall be a free projectile. No hidden launcher, guide, tether, or software-controlled outcome shall steer the ball or guarantee a score.
- The basket assembly shall detect a made shot and distinguish it from rim contact, backboard contact, ball-return movement, and other non-scoring events.
- The game shall return the ball to a ready position after a shot or provide a clear operator-recoverable fault indication. A new attempt shall not begin until the prior ball is cleared or accounted for.

## Control-by-wire and geometric control

- Player controls shall not require a direct mechanical linkage to the foos man. They shall produce logical commands consumed by the game controller, which shall coordinate actuators and sensors.
- The controller shall expose separate logical operations for rotational aiming, torso extension, and ball release. These operations shall be usable by the first-release game without requiring a network service.
- Rotational control shall use a calibrated geometric representation of orientation. It shall account for angular wrap, direction, mechanical limits, and the basket-facing zero reference rather than treating raw actuator output as an angle.
- Commanded rotation and extension shall be bounded to validated ranges. Reaching a software limit shall stop or reverse only the relevant commanded motion and shall not cause an unintended ball release.
- The controller shall monitor actuator position or a validated equivalent, ball presence, grip readiness, scoring, and fault inputs. It shall reject commands that are invalid for the current game state.
- A communication loss, stale command stream, sensor disagreement, or controller reset shall result in a documented safe state. Motion and release behavior after a fault shall be deterministic and shall not create a player hazard.
- The logical interface shall identify its target device so that a future revision can address multiple foos men. First-release commands may target only the single installed foos man.

## Game session and scoring

- The game shall perform a power-on self-test before enabling paid or normal play. A failed safety-critical or shot-critical self-test shall prevent play and present an operator-readable fault.
- A game session shall consist of a controller-configured number of shot attempts. The game shall clearly transition through attract, ready, shot-in-progress, result, and session-complete states.
- An attempt shall be consumed only by a valid ball release. A fault that prevents release shall not consume an attempt.
- A made basket shall award exactly one score for that attempt. Scoring shall be idempotent: one physical passage through the basket cannot produce multiple scores.
- The game shall display or otherwise communicate the result and remaining attempts, then reset for the next attempt or end the session.
- A machine fault after release shall be recorded and shall not be represented as a player miss caused by normal play. The operator policy for replaying or crediting an invalidated attempt shall be documented.

## Safety and fault handling

- The design shall undergo a documented mechanical, electrical, projectile, entrapment, and player-behavior risk assessment before public operation. Identified hazards shall be eliminated or controlled through the design.
- Pinch, shear, entanglement, and projectile hazards shall be guarded or otherwise controlled for players and bystanders. Players shall not need to touch the foos man, ball return, or internal mechanism during normal play.
- An accessible emergency stop and a means of full power isolation shall be provided. Emergency-stop and other safety-critical stopping functions shall not depend solely on game-application software.
- The cabinet and basket assembly shall be stable under intended play and foreseeable player contact. Balls shall be contained or returned without creating a tripping hazard in the intended installation.
- Electrical design, materials, wiring, grounding, and any required certifications shall satisfy the laws and venue requirements applicable to the installation location. Compliance shall be verified by appropriately qualified personnel; this document does not itself establish certification.
- Power loss, emergency stop, ball jam, sensor failure, and actuator stall shall each have a defined safe response. Restoration of power shall not cause unexpected rotation, extension, or ball release.
- The game shall detect or safely tolerate repeated invalid commands and release requests. A stuck release control shall not cause repeated shots.

## Operability and maintenance

- Production units shall retain versioned calibration and configuration for rotation zero and limits, extension endpoints, grip and release behavior, scoring detection, ball-return timing, and game defaults.
- Calibration values shall be authoritative on the game controller and shall not be overridable by a player-facing control or client.
- The operator interface shall expose fault codes and sufficient diagnostic information to distinguish aiming, extension, gripper, scoring, and ball-return failures.
- The design shall provide safe access for ball removal, jam clearing, cleaning, inspection, and replacement of wear items. Service access shall not require defeating safety controls during powered testing.
- Each production unit shall record its hardware configuration, controller software version, calibration version, and validation status.
- The game shall operate without internet connectivity. Loss of any optional external service shall not prevent a safe local game or require collection of player personal information.

# Section IV (narrowly scoped firm requirements)

These are exact, testable constraints. They supplement rather than replace Sections I–III.

## First-release topology

| Parameter | Required value |
| --- | --- |
| Human players per session | 1 |
| Baskets | 1 |
| Installed foos men | 1, identified as `foosman_0` |
| Active game balls | 1 |
| Foos-man base | Fixed during play |
| Shot type | Free throw from the calibrated fixed position |
| Ball flight | Physical and unguided after release |
| Passing or inter-foos-man transfer | Not installed |

## Logical control contract

The following is a transport-independent logical contract, not a mandate for a particular fieldbus, programming language, or network protocol. Angle and angular-rate values shall use radians and radians per second. Commands shall be validated by the game controller before actuation.

| Operation | Contract | First-release behavior |
| --- | --- | --- |
| `aim(target_id, angular_velocity_rad_s)` | Signed angular-rate request; zero requests a controlled stop. | `target_id` shall be `foosman_0`. The controller shall enforce calibrated direction, rate, and travel limits. |
| `set_extension(target_id, position_normalized)` | Normalized extension request from 0 through 1 inclusive. | 0 means fully retracted; 1 means the configured safe maximum extension. Values outside the range shall be rejected, not silently driven beyond a limit. |
| `release(target_id)` | Edge-triggered request for one ball release. | Accepted only in the ready-to-shoot state with referenced axes, ball present, grip confirmed, and no active fault. Repeated requests while held shall produce at most one release. |
| Orientation feedback | Calibrated orientation reported in radians. | Zero is the basket-facing reference. Positive rotation is counterclockwise when viewed from above. Wrapped feedback shall use the interval `(-pi, pi]`. |
| Extension feedback | Normalized actual or validated estimated extension. | 0 and 1 shall correspond to the calibrated retracted and safe-maximum endpoints. |
| State feedback | Current game state, ball state, attempt identifier, and active fault code. | Feedback shall allow a release, score, timeout, and fault to be associated with the correct attempt. |

The controller shall define behavior for stale or malformed commands. It shall not require the player-facing controls to know actuator calibration values.

## Required state constraints

- Ball release shall be disabled during self-test, attract mode, ball loading, ball return, scoring/result processing, session completion, and any fault state.
- Rotation and extension commands shall be disabled whenever motion is not explicitly permitted by the current state.
- A ready-to-shoot state shall require successful referencing of both motion axes, confirmed ball presence and magnetic grip, an empty or accounted-for ball path, and no latched safety or shot-critical fault.
- Scoring shall be attributed to at most one released attempt. Events arriving after the defined scoring window shall be diagnosed as possible sensor or ball-path faults rather than silently added to a later attempt.
- Emergency stop, power loss, and unrecoverable faults shall latch out normal play until the required reset or self-test sequence is complete.

## Controller-owned defaults

These defaults shall be stored in versioned game-controller configuration. They are not player-overridable values.

| Setting | Default | Notes |
| --- | ---: | --- |
| `attempts_per_game` | 3 | A valid release consumes one attempt. |
| `points_per_made_shot` | 1 | No additional score multiplier is applied in the first release. |
| `active_ball_count` | 1 | A second ball shall not be introduced to create a scoring event. |
| `default_target_id` | `foosman_0` | No other target is valid in the first release. |
| `shot_clock_enabled` | `false` | Ball-return and fault timeouts remain enabled. |
| `network_required_for_play` | `false` | The complete free-throw game shall run locally. |

Physical dimensions, actuator rates, force or current limits, sensor thresholds, debounce intervals, and timeouts shall be recorded as validated per-model or per-unit configuration before release. They shall not remain undocumented constants or be inferred from player input.

## Minimum acceptance checks

- A production-intent unit shall complete repeated full games covering made shots, missed shots, attempt exhaustion, restart, and session completion without staff intervention.
- Rotation tests shall verify basket-facing zero, positive direction, angular-wrap reporting, software limits, mechanical-limit protection, and controlled stop behavior.
- Extension tests shall verify both endpoints, command rejection outside `[0, 1]`, independent operation from release, and fault response.
- Grip and release tests shall verify that aiming and extension do not cause unintended release, one accepted request causes one release, and a held or repeated request cannot create additional shots.
- Scoring tests shall include makes, misses, rim and backboard contact, non-ball stimuli, ball-return movement, and events near attempt boundaries. No test shall produce duplicate or misattributed scores.
- Fault-injection tests shall cover power loss and restoration, emergency stop, communication loss, stuck controls, actuator stall, ball jam, and each shot-critical sensor failure.
- Ball-return testing shall demonstrate that the player can complete the configured game without reaching into the mechanism or manually retrieving a ball during normal operation.
- Configuration and calibration shall survive restart, reject unauthorized player changes, and be traceable to the unit's validation record.

# Cross-cutting definition of done

The product is commercially ready only when all of the following are true:

- Every firm first-release requirement has been verified on production-intent hardware in the intended operating configuration.
- The complete player journey, including start, all configured attempts, scoring, ball return, restart, and fault recovery, has passed repeated end-to-end testing.
- Safety validation is complete for the actual mechanical, electrical, control, and installation design. Required assessments, certifications, guards, emergency stops, and power-isolation measures are complete, with no unresolved safety-critical finding.
- Reliability testing under a representative arcade duty cycle has covered repeated shots, ball-return cycles, thermal behavior, power interruption, and expected wear items. Failures and maintenance intervals are documented.
- No unresolved defect can cause unintended motion, unintended release, electric shock, unsafe entrapment, false scoring, or loss of a paid attempt without the documented fault policy being applied.
- Mechanical drawings, electrical documentation, bill of materials, software and firmware versions, configuration schema, calibration procedure, test evidence, and known limitations are released and traceable to the validated unit configuration.
- Operator documentation covers installation, stability checks, daily inspection, cleaning, jam clearing, calibration, fault codes, preventive maintenance, wear-item replacement, and safe power isolation.
- Player-facing instructions and status indications have been checked with representative new users, and normal play does not require staff explanation or access to service areas.
- The game operates locally without internet access and does not require player accounts, personal information, or an external scoring service.
- All temporary test modes, bypasses, unsecured calibration interfaces, and development diagnostics have been removed or placed behind authenticated service access.

## Decision log

| ID | Initial decision |
| --- | --- |
| D-001 | The first release is a physical arcade free-throw game, not a virtual or screen-only simulation. |
| D-002 | The playfield has one basket and one foos man fixed in front of it. |
| D-003 | Player actions are rotation for aiming, pop-up midsection extension for jumping, and ball release for shooting. |
| D-004 | The ball is plastic with a ferrous core and is held by magnetic grip before release. |
| D-005 | Control-by-wire separates player intent from actuator implementation and provides the extension point for future foos men and passing. |
| D-006 | Rotational aiming uses calibrated geometric control with explicit angle, direction, and limit semantics. |
| D-007 | Multiple players, multiple foos men, passing, and expanded court play are deferred until after the first-release free-throw game. |

These decisions are inputs to the implementation plan. Changing one requires a new decision-log entry and corresponding updates to this document and the plan.

# Explicitly out of scope for the first release

Unless added by a later revision, the first release does not require:

- Multiple human players, multiple foos men, passing, catching, or coordinated multi-foos-man behavior. These are candidate **post-GA** expansions.
- Foos-man locomotion, a full court, layups, dunks, defensive play, rebounding opponents, or player-controlled basket movement.
- A virtual ball, simulated trajectory presented as the shot result, or software-selected shot outcomes.
- Regulation-basketball certification, professional training claims, or compatibility with player-supplied balls.
- Networked multiplayer, online accounts, cloud-required gameplay, remote scoring, or collection of player personal information.
- Integrated payment acceptance. A venue may provide an external start or credit signal, but payment hardware and cashless-account services are separate from the game requirements.
- Advanced tournaments, persistent player profiles, licensed team content, or additional game modes beyond the configured free-throw session.
- Autonomous passing or multi-agent geometric coordination. The first release requires only the target-addressable control abstraction needed to avoid blocking those later capabilities.