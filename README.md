# Kraken Swerve 2026

Java FRC drivetrain project using WPILib 2026.2.1, AdvantageKit 26.0.2, Phoenix 6, and PathPlanner. The real robot configuration uses four Kraken-powered TalonFX drive motors, four Kraken-powered TalonFX steer motors, four CANcoders, and a Pigeon 2. The template models Kraken X60 FOC motors for simulation and autonomous planning. [AdvantageKit TalonFX(S) setup guide](https://docs.advantagekit.org/getting-started/template-projects/talonfx-swerve-template/)

## Before deploying

**Replace the example hardware values with your team's measured and configured values.** Search the Java source for `TEAM TODO`. Use the checklist below for JSON settings and values that CTRE Tuner X can generate.

| Enter or verify | Where it goes |
| --- | --- |
| FRC team number | Run **WPILib: Set Team Number** in WPILib VS Code. This writes `teamNumber` in [WPILib preferences](.wpilib/wpilib_preferences.json). The project starts at `0`. |
| CAN bus name and Pigeon 2 | Set `kCANBus`, `kPigeonId`, and, if needed, the gyro mount orientation in `pigeonConfigs` in [TunerConstants.java](src/main/java/frc/robot/generated/TunerConstants.java). Use your CANivore name or `rio` for the roboRIO bus. |
| CAN IDs, directions, and absolute offsets for each module | In Tuner X, identify each drive TalonFX, steer TalonFX, and CANcoder. In [TunerConstants.java](src/main/java/frc/robot/generated/TunerConstants.java), enter the corresponding IDs, CANcoder offset in rotations, and steer/encoder direction flags for each corner. Check the left and right drive inversion flags. |
| Wheelbase, track width, and each module's position | Measure the module pivot centers and enter each signed `XPos` and `YPos` in [TunerConstants.java](src/main/java/frc/robot/generated/TunerConstants.java). Copy the positions in meters into the PathPlanner project settings. |
| Wheel radius, ratios, free speed, and steering feedback | Set loaded wheel radius, drive and steer reductions, coupling ratio, free speed at 12 V, and CANcoder feedback mode in [TunerConstants.java](src/main/java/frc/robot/generated/TunerConstants.java). Verify that the feedback mode matches your Phoenix license. |
| Motor model, current limits, and gains | Use your module vendor's starting values and characterize the robot. Check the drive slip current, steer stator current limit, and drive/steer PID and feedforward in [TunerConstants.java](src/main/java/frc/robot/generated/TunerConstants.java). For a different Kraken model or FOC mode, update the motor models in [Drive.java](src/main/java/frc/robot/subsystems/drive/Drive.java), [ModuleIOSim.java](src/main/java/frc/robot/subsystems/drive/ModuleIOSim.java), and PathPlanner. |
| Overall robot length and width | Measure the complete footprint including bumpers. Enter `robotLength` and `robotWidth` in meters in [PathPlanner settings](src/main/deploy/pathplanner/settings.json). |
| Ready-to-drive mass, yaw inertia, and wheel grip | Enter mass in kg, yaw moment of inertia in kg·m², and the dimensionless wheel coefficient of friction in [Drive.java](src/main/java/frc/robot/subsystems/drive/Drive.java) and [PathPlanner settings](src/main/deploy/pathplanner/settings.json). |
| Driver controller port | Set `DRIVER_CONTROLLER_PORT` in [RobotContainer.java](src/main/java/frc/robot/RobotContainer.java) to the Xbox controller's Driver Station USB slot. The example uses slot 0. |

### Module positions and CAN worksheet

Use the robot center as the origin. Positive X points forward and positive Y points left when facing forward from behind the robot. For a centered rectangular layout, X is half the front-to-back distance between pivots, and Y is half the left-to-right distance between pivots. Measure each pivot independently if the layout is asymmetric.

| Corner | Position signs | X / Y measured | Drive CAN ID | Steer CAN ID | CANcoder CAN ID | CANcoder offset (rotations) |
| --- | --- | --- | --- | --- | --- | --- |
| Front left | +X / +Y | ____ / ____ | ____ | ____ | ____ | ____ |
| Front right | +X / −Y | ____ / ____ | ____ | ____ | ____ | ____ |
| Back left | −X / +Y | ____ / ____ | ____ | ____ | ____ | ____ |
| Back right | −X / −Y | ____ / ____ | ____ | ____ | ____ | ____ |

The Java PathPlanner configuration reads the module locations, wheel radius, drive reduction, speed, and slip current from `TunerConstants`. Update the matching GUI settings when those values change so the planner and robot use the same model. PathPlanner uses meters for lengths, module positions, and wheel radius, and m/s for speed.

## Build and bring-up

1. Open this folder in WPILib 2026 VS Code. Build with `./gradlew build` or `.\gradlew.bat build` on Windows. Run `simulateJava` with the same wrapper for desktop testing.
2. Use Phoenix Tuner X to confirm that all 13 drive devices appear on the configured bus. Calibrate each CANcoder with the wheels pointed straight forward. The Tuner X swerve generator can produce `TunerConstants.java` for the all-CTRE setup. [AdvantageKit setup and calibration steps](https://docs.advantagekit.org/getting-started/template-projects/talonfx-swerve-template/)
3. With the chassis supported and the wheels clear of the floor, verify module order, forward wheel direction, and gyro heading before driving on the floor. Import [AdvantageScope Swerve Calibration.json](AdvantageScope%20Swerve%20Calibration.json) for the calibration views. Run the template's wheel-radius and feedforward characterization after basic steering and drive checks.
4. Add and tune your team's autonomous routines in PathPlanner. The template chooser includes characterization routines.

The default Xbox controls are field-relative. The left stick translates, the right stick rotates, holding **A** aims at 0° in the field-relative frame, **B** resets heading, and **X** commands an X-lock.

The baseline was assembled from the upstream `v26.0.2` tagged files using the release generation script. [Official release ZIP](https://github.com/Mechanical-Advantage/AdvantageKit/releases/download/v26.0.2/AdvantageKit_TalonFXSwerveTemplate.zip) · [Upstream generation script](https://github.com/Mechanical-Advantage/AdvantageKit/blob/v26.0.2/template_projects/generate_projects.sh)
