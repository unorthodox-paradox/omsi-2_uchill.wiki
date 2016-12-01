### Definitions

Abbreviation | Meaning
------------ | -------
*FX*, *AX*| Function and attribute labels, as per the [overview](./Manual#overview).
*EM* | *Engine-assisted mode*, an *operational mode* (see below) of F1.
*AM* | *A/C-based mode*, another operational mode of F1.
*FM* | *Fresh air mode*, a *setting* of A4.
*RM* | *Air recirculation mode*, another setting of A4.

### Introduction

The script implements three, or for clarity's sake, one *unconditionally* and two *conditionally* A/C-based functions. Two of them, the *driver's* and *passengers' A/C*, have much in common, and will therefore be discussed jointly in this section. As already hinted, the *A/C* component of the functions' names is not to be interpreted as the function necessarily being dependent on / using an actual A/C unit at all times.

F1, as suggested by its name, is responsible for heating and cooling the driver's compartment, and that alone. Consequently, its contribution to the overall cabin temperature—the script does not attempt to measure the temperature in the driver's area separately—is almost negligibly small. F2 is responsible for heating and cooling the main cabin area that the passengers occupy, and is only usable in vehicles featuring a roof-mounted A/C unit.

### Operational mode

Depending on its controlling button's state, F1 may operate in either of the two following primary modes: *EM* (button in "OFF" state) or *AM* (button in "ON" state). The former employs a mixture of cool and engine-heated air, while the latter supplies air whose temperature is regulated by the roof-mounted A/C unit (in vehicles not having one, the availability of a smaller, driver-dedicated imaginary one is assumed).

F2 has no such operational mode, as it is always backed by the exterior A/C unit.

### Output temperature - Driver's A/C

In EM, the temperature of the function's air output lies in the interval [t<sub>cool</sub>, t<sub>engine\*</sub>], depending directly on *A2*'s setting. The value of the "cool" lower bound is either equal to that of the environment, when A4 is in *FM* (button in "OFF" state), or that of the cabin, when A4 is in *RM* (button in "ON" state). The starred upper bound implies that, regardless of the engine's temperature, the output temperature never rises above safety limits.

In AM, the output temperature's interval likewise depends on A2, with its minimum and maximum values in this case varying based on several factors, including the A/C unit's effectiveness and the environmental temperature's departure from the A/C's *ideal* output temperature represented by A2's setting. A4 plays a role in this operational mode as well: In RM, the positive feedback loop occurring—the amount of air being processed during each frame is warmer or cooler than that the frame before, therefore being easier to warm up or cool down further by spending the same amount of energy—allows the A/C to attain *better*, i.e., closer to the desired ideal, output temperatures than those it would achieve in the same context under FM.

### Output temperature - Passengers' A/C

F2's output temperature depends on the same factors as F1's output temperature in AM, except for A2, the setting of which does not affect it. Specifically, depending on the context—heating or cooling—, the output temperature is based on a predefined constant "baseline", i.e., a specific *ideal* heating / cooling temperature, rather than A2's setting.

### Output volume - Driver's A/C

The volume of F1's air output generally depends on A3's setting. In EM, when A4 is in FM, the output volume additionally depends on the vehicle's velocity; in all other cases it is velocity-independent. Furthermore, in EM the maximum achievable output volume is the same regardless of A4, while in AM the maximum achievable output volume is considerably smaller when A4 is in RM than when it is in FM.

### Output volume - Passengers' A/C

F2's output volume depends on the same factors as F1's output volume in AM, except for A3, the setting of which does not affect it.

### Output humidity volume - Driver's A/C

The humidity of F1's air output, that is, the volume of water vapor "contained in" the air admitted into the vehicle's interior by the function (obviously) depends on the environmental level of humidity. It additionally varies based on the operational mode and A4's setting as follows: In EM and with A4 being in FM, the output's humidity is equal to the environmental humidity; in all other cases it is a mere fraction thereof.

### Output humidity volume - Passengers' A/C

F2's output humidity volume depends on the same factors as F1's output humidity volume does in AM.

### Overall function effectiveness

In general, a heating / cooling function's effectiveness depends both on its output temperature and its output volume. Taking both factors into account, the information of the previous sections can, for the vast majority of use cases, be condensed as follows:
- F2 is *(much) more* effective than F1.
- For the same set of A2, A3, and A4 settings, in a *heating* context, F1's effectiveness in EM mode is *better* than its effectiveness in AM.
- For the same set of A2, A3, and A4 settings, in a *cooling* context, F1's effectiveness in AM is *better* than the its effectiveness in EM.
- A4, when in RM, while improving the output temperature factor, severely reduces the output volume factor, thus actually bringing about a net performance *decrease*.
- In a *dehumidification* context, wherein the environmental level of humidity is *higher* than that of the cabin, both functions are *more* effective when A4 is in RM than when it is in FM (and, of course, *most* effective when they are switched off); when the environmental humidity is *lower* than the cabin, they are *more* effective when A4 is in FM than when it is set to RM.
- In a *humidification* context, wherein the environmental level of humidity is *higher* than that of the cabin, both functions are *more* effective when A4 is in FM than when it is in RM; when the environmental humidity is *lower* than that of the cabin, they are *more* effective when A4 is in RM than when it is set to FM (and, of course, *most* effective when they are switched off).

### Economy profile

Both functions (F1 only when in AM mode) feature a secondary operational mode—let's refer to it as a *profile* to avoid confusion—which, when in effect, causes the A/C unit to use *environmental* air as its heating or cooling agent, greatly enhancing its performance (and, at least in the real world, reducing its energy consumption—but that is subject to the engine and/or electrics scripts, thus falling outside of this modification's scope) as a consequence. This economy-like profile, also known as *free heating / cooling*, gets automatically applied when A4 is set to FM and either a) in a *heating* context, the environment happens (for whatever reason) to already be considerably *warmer* than the cabin, or b) in a *cooling* context, the environment is considerably *cooler* than the cabin. Once the aforementioned preconditions no longer hold, the function reverts to normal A/C-based operation.

### Maintenance profile

When [idle](#idle-states), both functions (F1 only while in AM) in most cases revert to a *maintenance-like* state, wherein their fan speeds—thus also their output volumes—are reduced, A4 is implicitly set to RM (regardless of its actual setting) and the output temperature is automatically adjusted to that of the cabin. For the duration of this profile's enforcement, the A/C unit remains in a disabled, "stand-by" state, and A4's indicator blinks.

### Sounds

Use of the two functions can trigger playback of up to (save for button sounds) five different sounds: two per function (one being fan- and one A/C-emitted) plus one allocated to (if present) the exterior A/C unit.

The volume of the fan-related ones among the sounds is affected by the corresponding function's output volume as well as the power supply (engine and battery state). The interior A/C sounds' volume is too affected by the function's output volume and power supply, as well as use of the economy and maintenance profiles—when either of the latter is active, this group of sounds gets disabled—and use of *[F3](./Humidity-management)*. Lastly, the exterior A/C sounds' volume depends on power supply and generally on which ones of all three A/C-based functions—F1, F2 and F3, weighted differently—are in use; in other words, its volume gets maximized when all functions are active.

### Inertia

From the instant either of the functions gets triggered (as a result of e.g. their controller being pushed or, in the case of F1 in AM, A2 being adjusted), several factors affect the overall delay, i.e., the time that must elapse, before they can begin actually contributing to the cabin's temperature (and its humidity, as a side effect) in the desired way; the primary among these factors are:
- A random propagation delay (F1 in AM) for the A/C unit to even acknowledge the activation signal.
- Unless eco mode applies (F1 in AM), the environmental temperature's departure from the (targeted) output temperature of each function.
- The time required for the A/C unit's heating / cooling circuit (F1 in AM) to reach a temperature that is "close enough" to the (targeted) output temperature of each function, so that its output can be perceived as "comfortable" by humans. In a heating context, for instance, if it is freezing cold outside, the A/C unit would not admit any air into the cabin until it is capable of heating it up to well above the freezing point.
- Lastly, the time needed by the fans to achieve the desired rotation speed.

The aforementioned "signal propagation" and fan speed adjustment factors apply to the corresponding function deactivation delays as well.

### Cabin heater coupling

As already mentioned in the [overview](./Manual#overview), *[F5](./Cabin-heaters)* acts as an attribute of F1 and F2. Specifically, the former *prevents* the latter (only applying to F1 when in AM) from outputting any air whatsoever if either of the following holds:
- When, in a *heating* context, the (targeted) output temperature of F1 and/or F2 is *significantly lower* than that achieved by F5; that is, when the A/C unit is unable to "compete" with the engine-assisted F5 and the air output of the functions it backs would, as a consequence, hinder rather than reinforce F5.
- When in a *heating* context that is "perceived" by F1 and F2 as being a *cooling* context, F5 has not yet fully cooled down and/or its controller is on the "ON" state. Wait—what? Yep, I know, this is somewhat confusing, so here is an example: Assume that you are heating up the vehicle via a combination of F1 and/or F2 *and* F5. Once the *maximum heating* cabin temperature is reached (which, by default, is equal for all functions), deactivation of all three gets triggered. F5, however, having a much higher heat and air volume [inertia](./Cabin-heaters#inertia) than the rest of them, will continue emitting considerable amounts of heat for some time following its deactivation event. When the environment is mildly cold to neutral, this "post-deactivation radiation" effect of F5 can cause the cabin's temperature to ascend well above F1's and/or F2's *minimum cooling* cabin temperature. This restriction will at that point prevent the latter from being automatically re-initiated *as if* a *cooling* context were in effect, until F5 has completely cooled down *and* has manually been disabled, preventing a wasting of energy.

### Idle states

Occasionally you will witness either function's controller's LED being in a *blinking* state (unless electrics are disabled), which generally indicates that the function (F1 only when in AM) is *inactive* or undergoing a *state transition*, i.e., being in the process of becoming active or inactive. The following table describes some such states that you are most likely to encounter:

Deactivation cause | What happens
------------------ | ------------
The environment is severely *cold* or *hot* and the A/C unit has been deactivated to prevent damage. | [Maintenance profile](#maintenance-profile)
The cabin temperature has exceeded the function's *maximum heating*, or has dropped below its *minimum* cooling limit, in a *heating* or *cooling* context, respectively. | Maintenance profile
Power supply is insufficient - engine is off. | Maintenance profile
Power supply is insufficient - master electrics switch is off or battery is depleted. No LED blinking will be occurring in this case of course. | General shut down
The heating / cooling circuit is still in the process of heating up / cooling down and its current output temperature is still, respectively, below or above the comfort limit (see also: [Inertia](#inertia)). | The A/C unit is active and its exterior sounds are audible, while the output volume of the functions affected, as well as their interior sounds—both fan- and A/C-emitted—are zeroed.
The A/C unit is in some other start-up or shut-down state. | Maintenance profile
F5 prevents the functions from starting (see also: [Cabin heater coupling](#cabin-heater-coupling)). | Maintenance profile

### Reference

This last section quickly goes over some of the customization facilities provided by the script and pertaining to the particular two functions.

#### Variables of potential interest

The following variables might be of some value to other scripts. Note that reassigning any of them externally will likely cause this script to break, unless you know what you are doing.

Variable | Purpose | Unit | Values
-------- | ------- | ---- | ------
`(driver|passenger)_ac_t_target` | Target F1 / F2 output temperature. | °C |
`(driver|passenger)_ac_t` | Current F1 / F2 output temperature. | °C |
`cabinair_Vrate_(driver|passenger)_ac_target` | Target F1 / F2 output volume rate. | m<sup>3</sup>/s | ≥ 0
`cabinair_Vrate_(driver|passenger)_ac` | Current F1 / F2 output volume rate. | m<sup>3</sup>/s | ≥ 0
`cabinair_Vrate_(driver|passenger)_ac_humidity` | Current F1 / F2 humidity-relevant output volume rate. | m<sup>3</sup>/s | ≥ 0
`cabinair_Qrate_(driver|passenger)_ac` | Current F1 / F2 temperature rate. | °C/s |
`(driver|passenger)_ac_start_stop_delay` | Aggregate F1 / F2 start / stop delay. | s | ≥ 0
`(driver|passenger)_ac_running_target` | Target F1 / F2 status. | | -1 = pre-heating/-cooling<br/>0 = stopped or running in maintenance<br/>1 = running normally<br/>2 = running in eco
`(driver|passenger)_ac_running` | Current F1 / F2 status. | | -1 = pre-heating/-cooling<br/>0 = stopped or running in maintenance<br/>1 = running normally<br/>2 = running in eco
`(driver|passenger)_ac_fan_sound_vol_target` | Target F1 / F2 fan sound volume. | | [0, 1]
`(driver|passenger)_ac_fan_sound_vol` | Current F1 / F2 fan sound volume. | | [0, 1]
`(driver|passenger)_ac_int_sound_vol_target` | Target F1 / F2 interior A/C sound volume. | | [0, 1]
`(driver|passenger)_ac_int_sound_vol` | Current F1 / F2 interior A/C sound volume. | | [0, 1]
`ac_ext_sound_vol_target` | Target exterior A/C sound volume. | | [0, 1]
`ac_ext_sound_vol` | Current exterior A/C sound volume. | | [0, 1]

#### Constants of potential interest

The following constants are among those affecting the two functions the most; many more are available.

Constant | Purpose | Unit | Values
-------- | ------- | ---- | ------
`cabinair_V` | The cabin's air's volume; *every* function's but *F4*'s effectiveness is *inversely proportional* to this value.| m<sup>3</sup> | > 0
`cabinair_A_(driver|passenger)_ac` | F1 / F2 area of air exchange. | m<sup>2</sup> | > 0
`driver_ac_min_selectable_t` | A2's minimum temperature setting. | °C | > 0
`driver_ac_min_max_selectable_t_interval` | A2's minimum - maximum temperature setting interval. | °C | > 0
`ac_cooling_cabin_t_min` | No cooling will take place by F1 (in AM) / F2 if the cabin is *cooler* than that. | °C | 
`ac_cooling_output_t_min` | Minimum output temperature the A/C unit can attain. | °C |
`ac_cooling_loss_per_degree` | Efficiency drop of the A/C unit per degree of F1's (in AM) / F2's target output temperature's departure from current environment (A4 in FM) or cabin (A4 in RM) temperature in a *cooling* context. | | (0, 1)
`ac_heating_cabin_t_max` | No heating will take place by F1 (in AM) / F2 if the cabin is *warmer* than that. | °C |
`ac_heating_output_t_max` | Maximum output temperature the A/C unit can attain. | °C |
`ac_heating_loss_per_degree` | Efficiency drop of the A/C unit per degree of F1's (in AM) / F2's target output temperature's departure from current environment (A4 in FM) or cabin (A4 in RM) temperature in a *heating* context. | | (0, 1)
`(driver|passenger)_ac_effectiveness` | Multiplied by<br/>`cabinair_A_(driver|passenger)_ac`<br/>to artificially decrease (when < 1) or increase (when > 1) F1's / F2's effectiveness, without affecting corresponding output temperatures. | | > 0
`number_of_passenger_ac_units` | Same as `(driver|passenger)_ac_effectiveness`. | | integer > 0

#### Macros

Whether you have found yourself in a situation where none of the exposed constants enable you to adapt the script's functionality sufficiently to your requirements, and are thus forced to modify the script itself, or just seek further information, consider visiting the macros enumerated below as a first step:

Macro | Purpose
----- | -------
`calculate_(driver|passenger)_ac_temps` | Calculates the F1's / F2's output temperature.
`actualize_(driver|passenger)_ac_status` | Activates or deactivates F1 / F2.
`calculate_(driver|passenger)_ac_air_exchange_volumes` | Calculates F1's / F2's output air / humidity volume.
`actualize_(driver|passenger|ext)_ac_sound` |
`cabinair_frame` |