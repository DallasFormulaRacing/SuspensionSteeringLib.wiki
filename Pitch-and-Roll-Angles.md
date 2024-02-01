### Prerequisite information

* Objective is to use the X, Y and Z values from the accelerometer to find the pitch and roll angles.
* Pitch angle:
  * Pitch angle refers to the rotation of the car about its lateral axis (X-axis), causing the front or rear to tilt up or down.
  * Changes in pitch affect aerodynamic balance, weight distribution, and tire grip. Pitching down increases front downforce, aiding in cornering but potentially reducing straight-line stability. Conversely, pitching up can increase rear grip but may reduce overall stability.
  * Typically, a race car uses a negative pitch angle, where the front of the car sits slightly lower than the rear, increasing frontal area. This is to help generate downforce, and thus, increase cornering speeds.

* Roll angle:
  * Roll angle represents the rotation of the car about its longitudinal axis (Z-axis), causing the vehicle to lean to one side.
  * Roll affects the car's weight transfer, cornering grip, and stability. Excessive roll can lead to reduced tire contact patch and compromised cornering performance. Proper roll control enhances cornering ability by maintaining optimal tire contact and minimizing body roll.

### Conversions and Formulas
* Formula for pitch: 
$\theta_{pitch} = atan2(\frac{Y}{\sqrt{X^2 + Z^2}})$

* Formula for roll:
$\theta_{roll} = atan2(- \frac{X}{Z})$