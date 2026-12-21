# PID Controller Documentation

## 1. Overview

This project implements a PID (Proportional, Integral, Derivative) controller using Python as a basic control system for robot motor speed regulation.

The implementation includes a PID control algorithm, motor speed simulation, configurable output limits, and an anti-windup mechanism using the Conditional Integration method.

The anti-windup mechanism is designed to prevent excessive integral accumulation when the controller output reaches its configured saturation limits.

## 2. PID Components

### 2.1 Proportional (P)

The proportional component calculates the control output based on the current error between the desired setpoint and the measured value.

### 2.2 Integral (I)

The integral component accumulates the error over time to reduce steady-state error.

### 2.3 Derivative (D)

The derivative component calculates the rate of change of error to help improve the controller response.

## 3. PID Equation

The PID controller uses the following equation:

Output = Kp × Error + Ki × Integral + Kd × Derivative

Where:

- Kp = Proportional gain
- Ki = Integral gain
- Kd = Derivative gain
- Error = Setpoint - Measured Value
- Integral = Accumulated error over time
- Derivative = Rate of change of error

## 4. Anti-Windup Implementation

The controller implements an anti-windup mechanism using Conditional Integration.

Integral windup occurs when the integral component continues accumulating error while the controller output has reached its saturation limit.

To prevent this condition, the controller checks whether the calculated output exceeds the configured minimum or maximum output limit.

The integral value is not updated when:

- The output exceeds the upper limit and the error is positive.
- The output falls below the lower limit and the error is negative.

When the error direction allows the controller to recover from saturation, integral accumulation is enabled again.

This approach helps prevent excessive integral accumulation and allows the controller to recover when the error changes direction.

## 5. Output Limits

The PID controller supports configurable minimum and maximum output limits through the `output_limits` parameter.

The default configuration is:

`output_limits=(None, None)`

This means that output limits are disabled unless explicitly configured.

When limits are provided, the controller restricts its output within the specified range.

For example:

`output_limits=(0, 100)`

This configuration limits the controller output between 0 and 100.

## 6. Simulation Parameters

The motor speed simulation uses the following parameters:

- Kp = 2.0
- Ki = 0.5
- Kd = 0.1
- Setpoint = 100
- Initial motor speed = 0
- Time interval (dt) = 0.1 seconds
- Simulation steps = 20

The simulation uses a simple motor response model to demonstrate how the PID controller adjusts the motor speed toward the desired setpoint.

## 7. Unit Testing

Unit testing is implemented using Python's built-in `unittest` framework.

A total of seven test cases are used to verify the PID controller functionality:

1. Proportional control calculation.
2. Integral control calculation.
3. Derivative control calculation.
4. Zero error condition.
5. Output upper limit.
6. Anti-windup upper limit.
7. Anti-windup recovery when the error changes direction.

All seven unit tests passed successfully during the final local testing.

To execute the tests, use the following command:

`PYTHONPATH=software python3 -m unittest discover -s tests -v`

## 8. Continuous Integration

The project uses GitHub Actions to automate the PID controller unit tests.

The CI workflow is configured in:

`.github/workflows/ci.yml`

The workflow runs on push events to the `main` and `feature/anti-windup` branches, as well as pull request events targeting the `main` branch.

The automated process checks out the repository, sets up Python 3.12, and executes the unit tests.

The GitHub Actions workflow completed successfully.

## 9. Future Development

Possible future improvements include:

- Integrating the PID controller with actual robot motor hardware.
- Implementing additional PID tuning methods.
- Evaluating controller performance under different operating conditions.
- Integrating the controller into a ROS 2 robot control system.
- Improving the motor simulation model to represent more realistic system behavior.
