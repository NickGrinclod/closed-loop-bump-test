# closed-loop-bump-test
Closed-loop bump test case study for wastewater level control and PID tuning
# Closed-Loop Bump Test — Wastewater Tank Level Control

A short controls case study on using a bump test to tune a PI controller for a wastewater tank with a variable-speed discharge pump.

The case study covers how to:

- Apply a small step to the pump speed command and record the tank level response.
- Identify the process dynamics from the response, including how to recognize an integrating tank.
- Use the test results to tune the PI controller and translate its output into a pump speed command through the variable-frequency drive (VFD).

The bump test is performed in manual mode to characterize the process. The PI controller then uses that information to regulate the tank level in closed-loop operation.

The process setup is reconstructed, and the numerical examples are illustrative.
