# Welcome to the Team 4373 Style Guide

This is the (evolving) style guide for Team 4373. This will be updated over time.

## Autonomous Commands

Autonomous command class names should begin with `Auton`, followed by a concise description of what the command does. For instance, `AutonDriveForward` or `AutonShootGoal` would be examples of acceptable command names.

## Teleop Commands

Unless a given subsystem has multiple commands, teleop commands should be named with the name of the subsystem followed by the word `Command`—for instance, the command for the subsystem `Intake` would be called `IntakeCommand`.

## Drivetrain Motor Configuration

Because we must inevitably configure a large number of motors in the drivetrain (often multiple times), it is necessary to maintain a clear organization of these motors. In any given series of configurations of motors, calls should follow the following order:

1. Left motors (1 then 2)
2. Right motors (1 then 2)
3. Middle motors (1 then 2)—this only applies to H-drive

This applies to the instantiation of motor variables, definitions of `set` methods (`setLeft`, `setRight`, etc.), and all other situations where multiple motors are referred to.