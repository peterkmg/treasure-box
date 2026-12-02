---
title: '[ADA] Endterm Test Sample 1'
---

# Nuclear Reactor Control System

Implement a concurrent control system for a nuclear reactor. A shared reactor core tracks the temperature, three sensors periodically apply temperature drift to the core, a supervisor calibrates the sensors and handles emergency cooling and shutdown, and a logger watches for critical temperatures and alerts the supervisor.

All tasks and protected objects are declared in the main procedure. Every task ends on its own when the system shuts down: nothing is aborted.

> `??` in the signatures means you have to decide the parameter mode. It may also be empty.

## Types and random generator

Declare the temperature drift subtype:

```ada
subtype Delta_Temp is Integer range -5 .. 25;
```

Create a protected object `Random_Gen` using `Ada.Numerics.Discrete_Random` instantiated with `Delta_Temp` to generate random drift values safely across tasks:

```ada
procedure Init;
```

Resets the random number generator seed.

```ada
function Random_Delta return Delta_Temp;
```

Returns a random value in `Delta_Temp`.

## Protected object `Reactor_Core`

`Reactor_Core` manages the shared state of the reactor.

In its private part, it holds:

- `active`: `Boolean`, initially `True`
- `temp`: `Integer`, initially `300`

Implement these operations:

```ada
procedure Update_Temp(dt: ?? Integer);
```

Adds `dt` to `temp` and prints the new temperature, for example:

```
Reactor temperature: 315
```

```ada
function Get_Temp return Integer;
```

Returns the current temperature `temp`.

```ada
function Is_Active return Boolean;
```

Returns the value of `active`.

```ada
procedure Deactivate;
```

Sets `active` to `False`.

## Task type `Sensor`

Declare a task type `Sensor` with a discriminant `id: Positive` and one entry:

```ada
entry Calibrate(dt: ?? Delta_Temp);
```

Behavior:

- Maintain a local drift variable `delta_t: Delta_Temp := 0;`.
- Loop while `Reactor_Core.Is_Active` is `True`.
- In each iteration, use a `select` statement:
  - **`accept Calibrate`**: set `delta_t` to the received `dt`.
  - **`or delay 0.3`**: call `Reactor_Core.Update_Temp(delta_t)` and print that the sensor updated the temperature, for example `Sensor 1 updated reactor temperature.`.

## Task `Supervisor`

`Supervisor` calibrates the sensors in turn and handles emergency cooling and shutdown.

Declare these entries:

```ada
entry Activate_Cooling_System;
entry Shutdown;
```

Behavior:

- Maintain a local variable `sensor_id: Positive := 1;` to cycle through the three sensors (`1`, `2`, `3`, then back to `1`).
- Loop indefinitely using a `select` statement:
  - **`accept Shutdown`**: call `Reactor_Core.Deactivate`, print `Reactor deactivated`, and exit the loop.
  - **`accept Activate_Cooling_System`**: call `Reactor_Core.Update_Temp(-200)` and print `Cooling activated`.
  - **`or delay 0.2`**:
    1. Call `Calibrate` on `sensors(sensor_id)` with a random value from `Random_Gen.Random_Delta`.
    2. Print that the sensor was calibrated, for example `Sensor 1 is calibrated`.
    3. Advance `sensor_id` to the next sensor (wrapping from `3` back to `1`).

## Task `Logger`

`Logger` monitors the reactor for critical temperatures.

Behavior:

- Loop while `Reactor_Core.Is_Active` is `True`.
- If `Reactor_Core.Get_Temp > 500`, call `Supervisor.Activate_Cooling_System` and print `Critical temperature detected, alerting supervisor!`.
- Wait `0.5` seconds (`delay 0.5;`) at the end of each iteration.

## Main unit

1. Declare an array `sensors` of 3 pointers to `Sensor`, indexed by `Positive range 1 .. 3`.
2. Initialize `Random_Gen` by calling `Random_Gen.Init`.
3. Create the 3 `Sensor` tasks in `sensors` with IDs `1`, `2`, and `3`.
4. Let the simulation run for `6.0` seconds (`delay 6.0;`).
5. Call `Supervisor.Shutdown` to stop the system.

## Example output

Timing and drift values are random, so your output will differ. A run may look like this:

```
Sensor 1 is calibrated
Reactor temperature: 300
Sensor 2 updated reactor temperature.
Reactor temperature: 300
Sensor 3 updated reactor temperature.
Sensor 2 is calibrated
Reactor temperature: 318
Sensor 1 updated reactor temperature.
...
Reactor temperature: 512
Sensor 3 updated reactor temperature.
Reactor temperature: 312
Cooling activated
Critical temperature detected, alerting supervisor!
...
Reactor deactivated
```

## Requirements to pass

- The project builds with its `.gpr` file without errors.
- The simulation runs for 6 seconds, triggers cooling whenever the temperature exceeds `500`, and terminates cleanly after `Supervisor.Shutdown` without hanging.
- Every task and protected object prints clear messages identifying its actions.
- You can only use the [Ada 2022 Standard](http://ada-auth.org/standards/ada22.html).

## Declaration

Copy the following declaration as a comment to the top of your main unit and fill in your name and Neptun code. A submission without it is not accepted.

```ada
-- Name:
-- Neptun code:
--
-- I declare that this solution is my own work. I did not copy it or any part
-- of it from others, I did not have it written by another person or by a
-- tool, and I did not pass it on to other students or make it public.
-- I understand every line of it and can explain it when asked.
--
-- According to the ELTE Student Regulations (Vol. II, 74/C), presenting the
-- work of another student, or a significant part of it, as one's own is a
-- disciplinary offence. Its most serious consequence can be dismissal from
-- the university.
```

## Submission

Submit a zip archive with all source files (`.ads`, `.adb`) and the project file (`.gpr`).
