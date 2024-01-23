## Definitions
- Slip Angle = difference between the direction a wheel is pointing and the direction a wheel is traveling. This may be different for all four wheels
- Cornering Stiffness = how much lateral force a wheel experiences at a given slip angle. Manufacturers often provide tables explaining what the cornering stiffness of their wheels will be under various conditions
- Understeer = car doesn't turn as much as the driver commands
- Neutral Steer = car turns exactly the way the driver commands
- Oversteer = car turns more than the driver commands

## Explanations

A moving car's velocity is made up of two components: longitudinal velocity (forwards and backwards), and lateral velocity (side to side). A car that is moving forwards or backwards has only a longitudinal velocity, and in order to turn, its wheels have to convert some of that to lateral velocity. The higher the lateral velocity, the tighter the turn. 

When a car is moving forwards, all four wheels are pointed forwards, so the slip angle is approximately zero. When the driver turns the front wheels to the side, the slip angle grows, which causes the front wheels to experience a lateral force, which results in the car turning. There is a linear relationship between slip angle and lateral force (which is why you turn the steering wheel more when you want to make a tighter turn), but only up to a point – past that "peak slip angle," even higher slip angles actually result in less lateral force.

Cornering stiffness is the ratio between the lateral force a wheel experiences and its slip angle. The higher the cornering stiffness, the more lateral force a wheel experiences at the same slip angle. 

Understeering, neutral steering, and oversteering occur due to differences in lateral forces at a car's front and rear, which are affected by slip angles. In understeering, the front wheels' slip angles are typically much larger than the rear wheels' and may exceed the peak slip angle, lowering the amount of lateral force acting on the front of the car. As a result, the turn is wider than what the driver commands.

In neutral steering, the front and rear wheel slip angles are approximately equal, leading to a more balanced distribution of lateral forces. In oversteering, the rear wheels' slip angles are typically much larger than the front wheels' and may exceed the peak slip angle, lowering the amount of lateral force acting on the rear of the car. As a result, the turn is narrower than what the driver commands. 

## Formulas
### - Slip Angle = Lateral Force / Cornering Stiffness
### - Lateral Force = Wheel Load * Lateral Acceleration

**Slip Angle in degrees**

**Lateral Force in N**

**Cornering Stiffness in N/degrees**

**Wheel Load in kgs**

**Lateral Acceleration in m/s^2**

Calculating the lateral force on each wheel requires the wheel load and lateral acceleration for each wheel. [Wheel Load Vs. Acceleration](https://github.com/DallasFormulaRacing/SuspensionSteeringLib/wiki/Wheel-Load-Vs.-Acceleration) explains how to calculate wheel load using data from the four linear potentiometers. The car has two analog accelerometers (currently being replaced with digital ones), one above the front axle and one above the rear axle. These can measure lateral acceleration (in the z-axis) in volts, which then have to be converted to m/s^2 in conversions.py. Once you have the wheel load and the lateral acceleration for each wheel, you can calculate the lateral force acting on each wheel.

The slip angle for each wheel is the lateral force divided by the cornering stiffness. 

### - Slip Angle = arctan(Lateral Velocity / Longitudinal Velocity)
### - Lateral Velocity at time t = Initial Lateral Velocity + Lateral Acceleration * Time
### - Longitudinal Velocity at time t = Initial Longitudinal Velocity + Longitudinal Acceleration * Time

**Slip Angle in degrees**

**Lateral and Longitudinal Velocity in m/s**

**Lateral and Longitudinal Acceleration in m/s^2**

**Time in seconds**

The two accelerometers (one above the front axle, one above the rear axle) provide a CSV file with the car's longitudinal acceleration (x-axis) and lateral acceleration (z-axis) at various points in time. Since the car's initial velocity is 0, you can calculate the car's longitudinal and lateral velocity at various points in time, which can be used to calculate slip angles.

Because there are two accelerometers and not four, you can get acceleration readings for the front and rear axles, but you can't get acceleration readings for individual wheels. This means you can't calculate slip angles for individual wheels, only for the front wheels and the back wheels. Therefore, this method should not be the primary method and should only be used to check the first method. 

## Graph Ideas
- Slip angle vs steering wheel angle (one graph for each wheel)

Steering wheel angle cannot be measured with linpots or accelerometers and requires a different sensor.

- Slip angle vs longitudinal velocity (one graph for each wheel)
- Slip angle vs wheel load (one graph for each wheel)
- Slip angle vs lateral force (one graph for each wheel)

## Further Reading
- Chapter 7 of Analysis Techniques for Racecar Data Acquisition (in Box folder)
- [Slip Angles - Tire Traction - Explained](https://www.youtube.com/watch?v=9bs2cEyK7Uo)
- [Understeer vs Oversteer - Explained](https://www.youtube.com/watch?v=CsVg2DE0ef8)
- [Deriving Car Slip Angles - Tire Slip](https://www.youtube.com/watch?v=1NTdXhLnA_w)
