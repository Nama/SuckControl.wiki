This page describes how you can use SuckControl.

## Hardware
SuckControl can only control what [LibreHardwareMonitor](/LibreHardwareMonitor/LibreHardwareMonitor) is able to control.
From my experience, all nvidia graphic cards work, but not AMD 5000 and 6000 series. All motherboards I tested worked. But from the [issues](/LibreHardwareMonitor/LibreHardwareMonitor/issues) it is clear, that there are not (properly) working motherboards, too. Some NVMes seem to be reporting 0°C.

I don't know if fan controllers are supported. Plugging the fans directly into your motherboard works. Of course, if you plugged your fan into your PSU, you wont be able to control it.

## General preparations
* Make sure, that you have set the fan ports to DC or PWM in the BIOS according to the fans you plugged in
* Disable automatic fan control in the BIOS for the fans you want to control with SuckControl
  * Same for the graphics card in MSI Afterburner and Geforce Experience (ALT+Z)
* Most of the PWM fans don't turn off at 0% speed (this can also depend on your motherboard)
  * A workaround would be to set the PWM fans to DC in the BIOS, but I wouldn't recommend that

## Interface
The interface is split into two parts. Rules and sensors.

### Rules
![Rules](/Nama/SuckControl/blob/main/images/rules.jpg)  
On the first start, there wont be any rules. Every rule is created by you. The header shows the temperature sensor and the first fan associated with this rule. Other fans aren't shown, but they are there.

Under the temperature sensor the temperatures are shown which you set. Same goes for the values under the fan, but the values are the speed of the fan. The speed of the fans between two temperature sensors is calculated, moves linear to the next one.

You can delete rules or turn them off.

### Sensors
The sensors are split into three columns.
* Fan controller speed sensors (0-100%)
* Fan speed sensors (RPM)
* Temperature sensors (°C)

![Sensors](/Nama/SuckControl/blob/main/images/sensors.jpg)


#### Fan controller sensors
The fan controller sensors have a slider to manually set a speed. This is never saved, testing only! This slider is disabled, if the fan controller is associated with an enabled rule. Disabling a rule enables the sliders.

The button is also only active, if the fan is not used in an active rule. This button sets the fan to default, "frees" it. Allowing the motherboard to control the fan again. Or the VBIOS of the graphic card.

#### Fan speed sensors
Shows the fan speed in RPM (revolutions per minute). The yellow cable of your fan transmits this info.

#### Temperature sensors
All the temperature sensors your system has available is shown here. You can freely use any of them in a rule.

### Renaming sensors
You can rename every sensor however you like. Just click on the name and a popup appears. Take your time identifying all the sensors before renaming them. You can use names more than once, like "CPU" for temperature, fan speed and fan controller. But you should avoid this if the Artemis feature is enabled.

## Artemis
You can enable the Artemis feature to send the sensor values to [Artemis](https://artemis-rgb.com/).
The [json plugin](https://github.com/Cheerpipe/Artemis.Plugins.Public/tree/master/src/Modules/Artemis.Plugins.Modules.Json) of Cheerpipe is required to be installed in Artemis for this feature to work. Download it on the Actions tab.
Refer to the [Artemis docs](https://wiki.artemis-rgb.com/en/guides/user) to learn how to use these data.

## Create a new rule
Click the plus sign in the bottom right corner to open the page for adding a new rule.
* Only fan controllers which aren't in a rule are shown, you can use one fan in one rule
* You can use several fans in one rule
  * All fans will be set to the same speed in this case (RPM will differ, depending on the fans)
* At least one temperature sensor and one fan need to be selected
* The next temperature and speed values need to be higher than the previous ones
* All the values are limited from 0 to 100
* At least the first values are required (this would set a static speed)
* Depending on your fan (DC, not PWM), the fan might start spinning at 40%-50% speed
  * Either stay with the lowest speed above this point, or change directly from 0% to 40% (set temp to 40 and speed 0, second values to temp 41 and speed 40%)
* Generally there shouldn't be any need to set the speed to 80% or higher (but test your rules and set them accordingly)