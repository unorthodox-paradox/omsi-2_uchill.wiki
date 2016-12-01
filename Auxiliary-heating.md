### Definitions

Abbreviation | Meaning
------------ | -------
*FX* | Function labels, as per the [overview](./Manual#overview).

### Introduction

This function interfaces with an (imaginary) auxiliary power unit to pre-heat the engine, as well as the water—which is normally engine-heated—employed by [F5](./Cabin-heaters), in order to, in the former case, assist ignition, as well as, in the latter, boost F5's initial effectiveness, under cold environmental conditions. When active, F4 also minimally and implicitly heats the cabin itself (actually the engine itself does, as a result of being--due to this function and/or normal operation--warmer than the cabin).

### Effectiveness

F4's effectiveness is proportional to the environmental temperature and the engine's volume; the second factor falls outside of this script's responsibilities, as it is the engine script that affects it.

### Sounds

F4 uses a single sound, whose maximum sound volume is statically defined.

### Inertia

F4's activation delay depends on the engine's temperature's negative departure from a minimum positive value considered "normal", as well as on a random signal propagation delay; its deactivation delay is entirely random.

### Idle states

When the function's controller's LED is in a blinking state, F4 is either in the process of starting up, or inactive because its targeted engine temperature—which is statically defined—has been achieved.

### Reference

This last section quickly goes over some of the customization facilities provided by the script and pertaining to the particular function.

#### Variables of potential interest

The following variables might be of some value to other scripts. Note that reassigning any of them externally will likely cause this script to break, unless you know what you are doing.

Variable | Purpose | Unit | Values
-------- | ------- | ---- | ------
`auxheat_active` | Whether F4 is active. | | 0 = false<br/>1 = true
`auxheat_start_stop_delay` | Aggregate F4 start / stop delay. | s | ≥ 0
`auxheat_sound_vol_target` | Target F4 sound volume. | | {0, 1}
`auxheat_sound_vol` | Current F4 sound volume. | | [0, 1]

#### Constants of potential interest

The following constants are among those affecting F4 the most; more are available.

Constant | Purpose | Unit | Values
-------- | ------- | ---- | ------
`heizung_Qrate_auxheat` | Rate at which F4 heats the engine. | J/s | > 0
`auxheat_engine_t_max` | F4 will stop heating the engine once the latter's temperature exceeds this value. | °C | > 0

#### Macros

Whether you have found yourself in a situation where none of the exposed constants enable you to adapt the script's functionality sufficiently to your requirements, and are thus forced to modify the script itself, or just seek further information, consider visiting the macros enumerated below as a first step:

Macro | Purpose
----- | -------
`actualize_auxheat_status` | Activates or deactivates F4.
`actualize_auxheat_sound` |
`cabinair_frame` | The section marked as auxheat-relevant towards the macro's end performs the actual engine heating.