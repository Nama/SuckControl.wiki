This page describes my experience how to position fans inside the computer case.

## General Info
### Fan size
The bigger the fan, the quieter it is.

### DC fans
DC fans don't have the feature to be controllable and have 3 pins. The controlling happens with lowering the voltage from 12v until 5v. That's also the reason, why DC fans wont start until the speed of 40%-50%. Take that in mind while creating a new rule.

### PWM fans
4 pin fans, which are controlled via a signal from the motherboard. They have a fixed range of RPM (200-1500RPM). Most of them can't be turned off, so the technical information should be checked before buying some.

### Intake speed
Always set the intake speed higher than the outtake speed, to avoid dust getting in from other holes of the case than from the intake fans.

## Goal
That would be to lower the temperatures of the components, but since that's already given, the goal is to have _airflows_.

Hot air needs to get out so cold air can flow in. Putting all fans to intake is not efficient. There are also some major things to consider.

### Way of the air
Cables and even graphic cards can be in the way of the airflow. If there is one single fan on the front for intake, this air is flowing through the graphics card and wont reach the CPU. The graphics card has his own fans which will just take the air. Also the graphics cards are so large, that there just isn't any way for the air to reach the CPU.

That means, that it is required to have two separate airflows. One on the upper part and one on the bottom part of the case. This shouldn't be a problem in most modern cases, if they don't have something between the graphics card and the front. Modern cases also allow to put fans in the upper and bottom front.
![Airflow](/Nama/SuckControl/blob/main/images/airflows.jpg)

### Upper part (CPU)
Tower coolers are considered to be the way to go, but this should apply to top-down coolers, too.
The CPU fan should blow to the back of the case (assuming there is a case fan) and since the fan is not directly on the wall of the case, there should be a case fan placed. CPU fans usually don't stop, so it's important to have the case fan blow a little faster than the CPU fan (test to find out the correct speeds and make separate rules).

The intake can be from the upper front or from the upper side of the case. Set the intake always faster than the outtake.

### Bottom part (GPU)
Always take in mind, that there aren't outtake case fans in the bottom part, since the graphics card blows the air out. Here are 3 possible intake options, depending on your case. Bottom front, bottom and side panel. It doesn't harm to use all fans, but at least one is required. Also the one on the side might be the best effective, since it blows directly on the heat sinks of the graphics card (makes 8°C difference for me).