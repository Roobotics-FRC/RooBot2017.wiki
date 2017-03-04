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

## Singletons

If a class is structured as a singleton, it should have a private constructor and an instance that is returned by a specially named method. This method should begin with the word `get`, followed by the name of the class in camel case. An example singleton is shown below:

```java
public class Climber extends Subsystem {
    private static Climber climber = null;

    public static Climber getClimber() {
        climber = climber == null ? new Climber() : climber;
        return climber;
    }

    private Climber() {
        // Do some setup here
    }
```

If you're not sure, copy the code above and alter it to fit your class.

## Git

Git is a vital part of the development workflow. As such, it is imperative that it be maintained in an orderly and logical fashion, as per the following guidelines:

* All Git commit messages must be in the present tense! This is standard Git convention, anyway. So, `Add Robot drive code` would be an acceptable Git commit message, but `Added drive code` would not.
* `master` branches should be protected (this is the responsibility of repo admins), especially on any large-scale projects, and certainly on the main robot repository. If you want to merge with `master`, submit a pull request and have a team member *thoroughly* look over your code.
    * The code review process is a vital part of ensuring that only functional code is merged into `master`. No code should ever be merged into the main branch without thorough vetting from team members and, if necessary, multiple rounds of code review.
    * The `master` branch should be for competition-ready code **only**. If you are adding functionality that has been tested but the rest of the repository is not ready, use the `development` branch.