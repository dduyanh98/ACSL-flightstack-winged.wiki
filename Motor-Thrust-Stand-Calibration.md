# Motor Thrust Stand Calibration

Use the ACSL thrust stand to measure static thrust as a function of the normalized motor command. Process four sweeps in MATLAB to obtain a command-to-thrust polynomial and an approximate thrust-to-command polynomial. The calibration applies to a specific tested system, which includes motors, propellers, and power conditions.

## 1. Equipment

| Equipment | Details|
| --- | --- |
| Lever-arm thrust stand | The motor sits on one side of the pivot and the lever presses on the scale on the other side. The ACSL stand has equal effective lever arms. |
|Digital Scales| Record steady thrusts |
| Dedicated thrust-stand ODROID | Runs the ROS 2 thrust-stand package and the Micro XRCE-DDS Agent. |
| Holybro Pixhawk 6C | Sends actuator commands to the ESC. |
| USB-to-UART adapter | Connects an ODROID to the Pixhawk. |
| Spektrum receiver and DX6 transmitter | Provides the RC link for the motor. |
| Telemetry link and QGroundControl ground station | Displays Pixhawk battery voltage while the motor is running. |
| Holybro PM07 v2.4 and Holybro PWM breakout | Distributes battery power |
| 6S battery, ESC, motor, and propeller | Driving the motors. |
| A monitor, keyboard, and mouse | Interface with the ODROID. |
| MATLAB and Excel | Data Processes |

![ACSL lever-arm stand with the scale on the left and pivot frame near the center](images/stand-overview.jpg)

![Motor mounting end of the lever with the propeller removed](images/motor-mount.jpg)

### 1.1 Required connections

| Path | Connection |
| --- | --- |
| ODROID interface | USB-C Adapter → ODROID power input; HDMI cable → monitor; USB keyboard and mouse → ODROID USB ports. |
| ODROID to Pixhawk | ODROID USB → USB-to-UART adapter and serial harness → Pixhawk TELEM2. |
| Battery to Pixhawk | 6S battery → PM07 battery input; PM07 PWR port → 6-pin JST-GH cable → Pixhawk 6C POWER1. |
| Pixhawk to QGroundControl | Pixhawk telemetry port TELEM1 → telemetry radio. Using another Holybro telemetry radio → computer running QGroundControl. |
| Transmitter stop | Paired transmitter → DSM receiver → receiver cable → Pixhawk DSM port. |
| Motor power and control | PM07 power output → ESC DC leads; Pixhawk actuator output PWMOUT channel → PWM breakout channel 1 → ESC signal input; ESC three-phase leads → motor. |

Refer to the two bench photos below when identifying the boards and cables. 2 motors are required for the X8 thrust calibration. In such cases, establish a second connection from PM07 PWR port to Pixhawk POWER 2 and from PWM breakout channel 2 to the second motor.

![Pixhawk 6C, bench serial adapter, DSM receiver, and PM07 board](images/bench-electronics.jpg)

![Holybro PM07 v2.4 board and PWM breakout](images/pm07-and-pwm-breakout.jpg)


## 2. Prepare the stand

1. With the propulsion battery disconnected and the propeller removed, secure the stand and verify that the lever moves freely and the wiring does not pull the motor end.
2. Identify the point where the lever contacts the scale and the motor’s thrust line. Measure their effective perpendicular distances from the pivot and make sure there is a 1:1 lever ratio. With both motors running at equal lever arms, the scale measures their combined static thrust.
3. Bring up QGroundControl and DX6 transmitter. With the propeller still removed, confirm that QGroundControl receives live voltage and that arming sequence and killing switch works properly. Insert the propellers. Verify that the propellers rotate in the intended direction. If not, switch any 2 connections between the ESC three-phase lead and motor.

## 3. Start the ODROID thrust-stand software

Open **three terminals on the ODROID**: Terminal A runs the agent, Terminal B edits the motor command, and Terminal C runs the motor node. Keep all three open during the sweep.

### 3.1 Terminal A — Micro XRCE-DDS Agent

```bash
cd ~/ws_thrust_stand
source ./install/local_setup.bash
cd ~
./start_uxrce.sh
```

Leave Terminal A running and confirm that the Pixhawk client connects.

### 3.2 Terminal B — edit the motor command

```bash
cd ~/ws_thrust_stand
source ./install/local_setup.bash
nano ./src/thrust_stand/params/config.json
```

Set `MotorsCommands.motor_1` to the target command. Keep the other seven motor entries at zero. For the first ascending point:

```json
{
  "MotorsCommands": {
    "motor_1": 0.05,
    "motor_2": 0.0,
    "motor_3": 0.0,
    "motor_4": 0.0,
    "motor_5": 0.0,
    "motor_6": 0.0,
    "motor_7": 0.0,
    "motor_8": 0.0
  }
}
```

Save with **Ctrl+O**, press **Enter**, then exit nano with **Ctrl+X**. Use Terminal B to edit each subsequent point.

### 3.3 Terminal C — run the motor node

```bash
cd ~/ws_thrust_stand
source ./install/local_setup.bash
ros2 run thrust_stand control_motors
```

Record the tare value on the digital scale. Run the command in Terminal C. Record the stablized scale measurement and the live voltage. Immediately hit the kill switch button. Then press **Ctrl+C in Terminal C**. Press **Up Arrow**, then **Enter**, to run the same command again. Leave Terminal A running throughout.

## 4. Collect four thrust sweeps

A sweep consists of 21 separate steady-command points. Start each sweep with a freshly charged approved 6S pack and a sufficiently cool motor. 

| Run | Direction | Normalized commands |
| --- | --- | --- |
| 1 | Ascending | `0.05, 0.10, 0.15, …, 1.00` |
| 2 | Descending | `1.00, 0.95, 0.90, …, 0.05` |
| 3 | Ascending | `0.05, 0.10, 0.15, …, 1.00` |
| 4 | Descending | `1.00, 0.95, 0.90, …, 0.05` |

At each point:

1. With the motor stopped and the stand settled, read and record the tare baseline.
2. Record the target normalized command. Set Motor 1 and start the thrust-stand node using Section 3.
3. Once the scale has stabilized, record the steady scale reading and QGroundControl live voltage at the same point. 
4. Stop the motor using the kill switch button and stop the publisher. 
5. After the last point, disconnect the battery. Inspect the stand and allow the motor and ESC to cool before the next sweep. Follow the same recording convention for all four runs.

## 5. Prepare the workbooks

### 5.1 Thrust workbook

Create `data/<motor_id>.xlsx` with one worksheet per physical sweep. Use the column order and headings below. 

| Column | Heading | Entry or Formula |
| --- | --- | --- |
| A | Battery Voltage (V) | QGroundControl pack voltage during the steady run |
| B | Control Input | Normalized command from 0.05 to 1.00 |
| C | Tare Value (g) | Signed stationary scale reading |
| D | Steady Thrust (g) | Scale reading with the motor running |
| E | Corrected Thrust (g) | Steady thrust minus tare value |
| F | Corrected Thrust (Kg) | Corrected thrust divided by 1000 |
| G | Corrected Thrust (N) | Corrected thrust in kg times 9.81 |

An example workbook, `dyx_x2807_1300kv.xlsx`, is provided to show the worksheet layout and column headings.

### 5.2 Rotor-speed workbook

Create `data/<motor_id>_rpm.xlsx` with `Control Input` and `RPM` columns on the first worksheet. Look up the data sheet for the corresponding motor and use its RPM data, checking that the propeller and voltage match the test setup.

## 6. Generate motor polynomials in MATLAB

1. Put `<motor_id>.xlsx` and `<motor_id>_rpm.xlsx` in `matlab-scripts/motor-thrust-polynomial/data/`. Make sure matching commands occupy the same row on all four thrust sheets.
2. In MATLAB, set `matlab-scripts/motor-thrust-polynomial` as the current folder and open `motor_thrust_polynomial.m`.
3. Set `F` to `<motor_id>` and `parameters.D` to the tested propeller diameter in meters. For the five-point RPM example, set `parameters.order_rps = 3`.
4. Click **Run**. Review the plots and find the result at `output/<motor_id>/<motor_id>_calibration.json`.

## 7. Worked example

The supplied thrust workbook has 80 measurements across four sheets. 

![Corrected thrust for the four sweeps and their mean in grams-equivalent and newtons](images/x2807-four-sweeps.png)

![Measured mean thrust and the seventh-degree fit over the bench command range](images/x2807-forward-fit.png)

![Forward and approximate inverse thrust maps for the four aligned runs](images/x2807-forward-inverse.png)



![Angular speed plot using the five V2808 reference values](images/v2808-reference-speed.png)

![Torque estimate derived by the script using the reference speed data and a 7-inch diameter assumption](images/reference-derived-torque.png)

