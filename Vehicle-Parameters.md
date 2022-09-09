The simulation is based on iterative algorithms that update the physics state in small delta time steps.

# Steering

* **Base Angle [deg]** - The mean steering angle between the steered wheels.
* **Steering Ratio Curve [scale]** - The height of the steering ratio curve. It changes the steering progression/sensitivity around 0.
* **Ackermann [%]** - The Ackermann steering geometry: 0% - all steered wheels have the same angle, 100% - all the turning radii of the wheels intersect at one point.

![](https://github.com/raving-bots/expansim-docs/blob/main/images/xsim_steering_angle.png)

# Suspension

The wheel suspension simulation uses a mass-spring-damper model:

`Force = - Spring_Stiffness * Current_Displacement - Spring_Damper * Current_Velocity`

The `Current_Displacement` is 0 when the suspension is fully decompressed. In a fully compressed state, the `Current_Displacement` is equal to the suspension `Travel_Distance`.

The suspension parameters abstract from the mechanical construction and describe the resultant forces acting on the wheel.

## Shock Absorber

The shock absorber connects the wheel hub with the vehicle body.

* **Spring Stiffness [N/m]** - The stiffness factor of the shock absorber spring. The force is proportional to the displacement.
* **Bump Damping [N/(m/s)]** - The bump damping factor of the shock absorber damper.
* **Rebound Damping [N/(m/s)]** - The rebound damping factor of the shock absorber damper.
* **Travel Distance [m]** - The distance between minimum and maximum compression of the suspension.
* **Position Offset [m]** - The vertical position of the shock absorber and wheel hub.

![](https://github.com/raving-bots/expansim-docs/blob/main/images/xsim_suspension_shock_absorber.png)

## Anti-Roll Bar

The anti-roll bar is a virtual line that connects the opposite wheels. At each end, it is connected to a wheel using a linear spring-damper joint. The wheel and the anti-roll bar are attracted to each other. The virtual anti-roll bar can only move vertically without rotation in relation to the vehicle body.

* **Stiffness [N/m]** - The stiffness factor of the anti-roll bar between connected wheels.
* **Damping [N/(m/s)]** - The damping factor of the anti-roll bar between connected wheels.

![](https://github.com/raving-bots/expansim-docs/blob/main/images/xsim_suspension_anti-roll_bar.png)

# Brake

* **Service [Nm]** - The torque of the service brake.
* **Parking [Nm]** - The torque of the parking (hand) brake.
* **System [enum]** - The brake system type: (0) - single, (1) - double. In a _single system_, service and parking brakes are handled by one mechanism (eg., a disc). In a _double system_, service and parking brakes are handled independently (eg., by a disc and a drum).

# Tyre

# Tread