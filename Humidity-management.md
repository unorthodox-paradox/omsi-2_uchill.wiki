### Definitions

Abbreviation | Meaning
------------ | -------
*FX*, *AX*| Function and attribute labels, as per the [overview](./Manual#overview).
*AM* | *A/C-based mode*, an *operational mode* (see below) of F3.
*CM* | *Cabin heater-based mode*, another *operational mode* of F3.
*AP* | *Activation profile* (see below)
*MS* | *Manual setting* of AP.
*AS* | *Automatic setting* of AP.

### Introduction

This function provides humidity management capabilities to the vehicle: *Dehumidification* (*reducing* the cabin's air's level of humidity when the former is too *humid*) and *humidification* (*increasing* the cabin's air's level of humidity when the former is too *dry*). It does not (directly) affect the cabin's temperature.

### Operational mode

Depending on whether the vehicle features a roof-mounted A/C unit or not, the function may operate in either of the two following primary modes: *AM* (A/C unit present) or *CM* (A/C unit absent). The former leverages the A/C unit's functionality for both dehumidification and humidification purposes, while the latter is simply tied to the [cabin heater](./Cabin-heaters) function *(F5)*, providing solely dehumidification. Note that, strictly speaking, F3 is only a *real* function when operating in AM—in CM it is F5 that performs the actual work, while dehumidification is merely a side effect.

### Effectiveness

The function's output volume—the amount of moisture it is capable of removing from (in a dehumidification context), or inserting into (in a humidification context) the cabin *per time unit*—is (in a mathematical sense) a function of the A/C unit's or [F5's](./Cabin-heaters#effectiveness) effectiveness, in AM and CM respectively, with AM generally being considered *more* effective than CM, due to being temperature rate-independent. In AM, the *maximum* achievable positive or negative humidity contribution of the function is additionally *[AP](#activation-profile-and-ac-based-heating--cooling-function-coupling)*-dependent.

F3's effectiveness is naturally further affected, albeit only implicitly, by a number of other factors, including:
- The environmental level of humidity; when *greater* than that of the cabin, F3's effectiveness is *decreased* in a *dehumidification* context, and *increased* in a *humidification* context; when *lower* than that of the cabin, F3's effectiveness is *increased* in a *dehumidification* context, and *decreased* in a *humidification* context.
- Likewise, windows' and doors' opening states, as well as *[F1](./Driver's-and-passengers'-A-C#output-volume---drivers-ac)* and *[F2](./Driver's-and-passengers'-A-C#output-volume---passengers-ac)*.
It should also be noted that the "perceived" effectiveness of the function—increase or decline in *relative* cabin humidity—varies significantly depending on the cabin's temperature. In general, the lower the cabin temperature, the higher the perceived effectiveness.

### Activation profile and A/C-based heating / cooling function coupling

The function features a secondary operational mode—let's refer to it as a profile to avoid confusion—that controls its "lifecycle", specifically with regard to its activation and deactivation conditions. Two settings pertain to this profile: *Manual (MS)* and *automatic (AS)*. The former applies regardless of the operational mode, whenever the function gets triggered as a result of its controller being pushed; the latter applies only in AM, in those cases where the function gets activated as the result of another function's operation.

As already mentioned in the [overview](./Manual#overview), *F1* and *F2* act as attributes of F3 when the latter is in AM. Specifically F3 is activated in AS-AP when, and for as long as, the following preconditions hold:
- F3's controller is in its "OFF" state,
- either or both of F1 (in AM), F2 are *active*, i.e., are in a *non*-[idle](./Driver's-and-passengers'-A-C#idle-states) state and their [eco profile](./Driver's-and-passengers'-A-C#economy-profile) is *not* in effect), and
- cabin humidity levels are high or low enough for dehumidification or humidification respectively to be applicable.

When in AS-AP, the LED indicator of F3's controller *blinks*.

### Sounds

Humidity management has no sounds of its own, depending either on [F2's](./Driver's-and-passengers'-A-C#sounds), when in AM, or on [F5's](./Cabin-heaters#sounds) sounds, when in CM; in the former case it only uses the *interior* and *exterior A/C*-related ones of F2's sounds. The function's sound volume is static.

### F5 vs F3 in CM

Both do the exact same thing, that is, both heat up the cabin via the cabin heaters. The (subtle) difference between the two lies in their (de-)activation conditions:
- The former can be activated provided that the cabin's temperature is *below* F5's *maximum heating* cabin temperature. When active, it will keep on heating the cabin until this condition is satisfied, disregarding the level of cabin humidity, and "overriding" F3's "opinion" on the matter.
- The latter can likewise be activated provided that the cabin's temperature is low enough, but with the additional constraint that the cabin's humidity is *high* enough as well. When *either* of the two conditions is no longer true, F3 will become disabled and unavailable for use.

### Inertia

From the instant the function gets triggered (as a result of e.g. its controller being pushed), several factors affect the overall delay, i.e., the time that must elapse, before it can begin actually contributing to the cabin's humidity, including:
- A random propagation delay for either the A/C unit (when F3 is in AM) or the cabin heaters (in CM) to even acknowledge the activation signal. This factor affects F3's deactivation delay as well.
- In AM, the environmental humidity level's departure from the (targeted) cabin humidity.
- In CM, the engine temperature's *negative* departure from a positive value considered "normal".

### Idle states

Unless F3 is active in AM / AS-AP, its controller's LED being in a *blinking* state indicates that the function is *inactive* or currently undergoing a *state transition*, i.e., being in the process of becoming active or inactive. Possible reasons:
- The cabin humidity has dropped below F3's *minimum*, or has exceeded its *maximum humidity* limit, in a *dehumidification* or *humidification* context, respectively.
- In AM, when the A/C unit has been deactivated to prevent damage due to the environment being severely cold or hot.
- In CM, when the engine has not yet warmed up sufficiently, or when the cabin's temperature has exceeded F5's *maximum heating* cabin temperature.
- The engine is not running, the master electrics switch is off or the battery is depleted; no blinking will occur in the latter case of course.

Consequently:
- In AM, the A/C unit is deactivated, unless needed by another function.
- In CM, the cabin heaters are deactivated, unless F5 is itself still active.
- F3's contribution to the volume of the sounds of F1 / F2 (AM) or F5 (CM) it uses is zeroed.

### Reference

This last section quickly goes over some of the customization facilities provided by the script and pertaining to the particular function.

#### Variables of potential interest

The following variables might be of some value to other scripts. Note that reassigning any of them externally will likely cause this script to break, unless you know what you are doing.

Variable | Purpose | Unit | Values
-------- | ------- | ---- | ------
`auto_humidity_management` | Whether F3 is active in AM / AS-AP. | |  0 = false<br/>1 = true
`ac_humidity_management_active` | Whether F3 is active in AM, regardless of the AP in effect. | | 0 = false<br/>1 = true
`auto_humidity_management_start_stop_delay` | Aggregate F3 start / stop delay. | s | > 0
`cabin_heater_dehumidification_active` | Whether F3 is active in CM. | | 0 = false<br/>1 = true

#### Constants of potential interest

The following constants are among those affecting F3 the most; many more are available.

Constant | Purpose | Unit | Values
-------- | ------- | ---- | ------
`cabinair_V` | The cabin's air volume; *every* function's but *F4*'s effectiveness is *inversely proportional* to this value. | m<sup>3</sup> | > 0
`auto_humidity_management_dehumidification_start_rel_cabin_humidity_max` | F3 in AM / AS-AP will only get triggered for *dehumidification* when the cabin's *relative* humidity *exceeds* this threshold. | | (0, 1)
`auto_humidity_management_humidification_start_rel_cabin_humidity_min` | F3 in AM / AS-AP will stop *dehumidifying* the cabin's air when its *relative* humidity falls *below* this limit. | | (0, 1)
`auto_humidity_management_dehumidification_stop_rel_cabin_humidity_min` | F3 in AM / AS-AP will only get triggered for *humidification* when the cabin's *relative* humidity is *lower* than this threshold. | | (0, 1)
`auto_humidity_management_humidification_stop_rel_cabin_humidity_max` | F3 in AM / AS-AP will stop *humidifying* the cabin's air when its *relative* humidity *exceeds* this limit. | | (0, 1)
`dehumidification_cabin_rel_humidity_min` | F3 in CM or AM / MS-AP will stop *dehumidifying* the cabin's air when its *relative* humidity falls *below* this limit. | | (0, 1)    
`humidification_cabin_rel_humidity_max` | F3 in CM or AM / MS-AP will stop *humidifying* the cabin's air when its *relative* humidity *exceeds* this limit. | | (0, 1)
`dehumidification_effectiveness` | F3 in AM will decrease the cabin's *relative* humidity at this *ideal* rate. | | (0, 1)
`humidification_effectiveness` | F3 in AM will increase the cabin's *relative* humidify at this *ideal* rate. | | (0, 1)

#### Macros

Whether you have found yourself in a situation where none of the exposed constants enable you to adapt the script's functionality sufficiently to your requirements, and are thus forced to modify the script itself, or just seek further information, consider visiting the macros enumerated below as a first step:

Macro | Purpose
----- | -------
`actualize_auto_humidity_management_status` | Signals activation or deactivation of F3 in AM / AS-AP to the macro below.
`actualize_ac_humidity_management_status` | Enables or disables F3 in AM.
`cabinair_frame` | The section marked as humidity-relevant towards the macro's end performs the steps required to actually increase or decrease the cabin's humidity.