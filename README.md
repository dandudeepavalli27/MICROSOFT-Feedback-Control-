# MICROSOFT-Feedback-Control-
Aim
To compute the control error in a feedback control system.
General Objective
To understand feedback control systems and how error calculation helps in correcting system behavior in autonomous systems.
Specific Objective
To compute control error using:
Error
=
Setpoint
−
Actual
Error=Setpoint−Actual
Given:
Setpoint = 10
Actual = 7
Dataset
PID Control Dataset
Source: Arduino PID Library
Procedure
Input setpoint value
Input actual value
Apply error formula
Compute error
Display result
Algorithm
Start
Input setpoint and actual value
Compute error = setpoint − actual
Display result
Stop
Code Logic
error = setpoint - actual
Python Code
# SESSION 23 – Feedback Control (Error Calculation)

# Step 1: Input values
setpoint = 10
actual = 7

# Step 2: Compute error
error = setpoint - actual

# Step 3: Display result
print("Control Error =", error)

print("\nProgram Executed Successfully")
Output
Control Error = 3

Program Executed Successfully
Result
The computed control error is:
Error = 3
Industry Application
Feedback control is used in:
Robotics control systems
Automation systems
Temperature control
Motor control
Companies like Microsoft use this in:
AI systems
Robotics platforms
Control systems
Conclusion
Error calculation is a fundamental step in feedback control systems, enabling continuous correction and stable system performance.
