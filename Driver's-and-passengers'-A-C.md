### Driver's and passengers' A/C

The script implements three, or for clarity's sake, one *unconditionally* and two *conditionally* A/C-based functions. Two of them, the *driver's* and *passengers' A/C* (labeled *F1*, *F2* respectively in the given in the [function overview](./Manual#overview)), have much in common, and will therefore be discussed jointly in this section. As already hinted, the *A/C* component of the functions' names is not to be interpreted as the function necessarily being dependent on / using an actual A/C unit at all times.

*F1*, as suggested by its name, is responsible for heating and cooling the driver's compartment, and that alone. Consequently, its contribution to the overall cabin temperature (the script does not attempt to measure the temperature in the driver's area separately) is almost negligibly small. *F2* is responsible for heating and cooling the main cabin area that the passengers occupy, and is only usable in vehicles featuring a roof-mounted A/C unit.

#### Operational mode

Depending on its controlling button's state, *F1* operates in two primary modes: *Engine-assisted* (button in "OFF" state) or *A/C-based* (button in "ON" state). The former employs a mixture of cool and engine-heated air, while the later supplies air whose temperature is regulated by the roof-mounted A/C unit (in vehicles not having one, the availability of a smaller, driver-dedicated imaginary one is assumed).

*F2* has no such operational mode, as it is always backed by the exterior A/C unit.

#### Output temperature - *F1*

In *engine-assisted* mode, the temperature of the function's air output lies in the interval [t<sub>cool</sub>, t<sub>engine\*</sub>], depending directly on *A2*'s setting. The value of the "cool" lower bound is either equal to that of the environment, when *A4* is in *fresh air* (button in "OFF" state) mode, or that of the cabin, when *A4* is in *air recirculation* (button in "ON" state) mode. The starred upper bound implies that, regardless of the engine's temperature, the output temperature never rises above safety limits.

In *A/C-assisted* mode, the output temperature's interval is [t<sub>A/C-min</sub>, t<sub>A/C-max</sub>], depending likewise on *A2*. The minimum and maximum values in this case depend on several factors, including the A/C unit's effectiveness and the environmental temperature's departure from the A/C's *ideal* output temperature represented by *A2*'s setting. *A4* plays a role in this operational mode as well: In *air recirculation* mode, the positive feedback loop occurring—the amount of air being processed during each frame is warmer or cooler than that the frame before, therefore being easier to warm up or cool down further by spending the same amount of energy—allows the A/C to attain *better*, i.e., closer to the desired ideal, output temperatures than those it would achieve in the same context under *fresh air* mode.

For details on how the output temperature is determined, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `calculate_driver_ac_temps` macro.

#### Output temperature - *F2*

*F2*'s output temperature depends on the same factors as *F1*'s output temperature in *A/C-assisted* mode, except for *A2*, the setting of which does not affect it. Specifically, depending on the context—heating or cooling—, the output temperature is based on a predefined constant "baseline", i.e., a specific *ideal* heating / cooling temperature, rather than *A2*'s setting.

For details on how the output temperature is determined, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `calculate_passenger_ac_temps` macro.

#### Output volume - *F1*

The volume of *F1*'s air output generally depends on *A3*'s setting. In *engine-assisted* mode, when *A4* is in *fresh air* mode, the output volume additionally depends on the vehicle's velocity; in all other cases it is velocity-independent. Furthermore, in *engine-assisted* mode the maximum achievable output volume is the same regardless of *A4*, while in *A/C-based* mode the maximum achievable output volume is considerably smaller when *A4* is in *air recirculation* mode than it is in *fresh air* mode.

For details on how the output volume is determined, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `calculate_driver_ac_air_exchange_volumes` macro.

#### Output volume - *F2*

*F2*'s output volume depends on the same factors as *F1*'s output volume in *A/C-assisted* mode, except for *A3*, the setting of which does not affect it.

For details on how the output volume is determined, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `calculate_passenger_ac_air_exchange_volumes` macro.

#### Output humidity volume - *F1*

The humidity of *F1*'s air output, that is, the volume of water vapor "contained in" the air admitted into the vehicle's interior by the function (obviously) depends on the environmental humidity. It additionally varies based on the operational mode and *A4*'s setting as follows: In *engine-assisted* mode and with *A4* being in *fresh air* mode, the output's humidity is equal to the environmental humidity; in all other cases it is a mere fraction thereof.

For details on how the output humidity volume is determined, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `calculate_driver_ac_air_exchange_volumes` macro.

#### Output humidity volume - *F2*

*F2*'s output humidity volume depends on the same factors as *F1*'s output humidity volume in *A/C-assisted* mode.

For details on how the output humidity volume is determined, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `calculate_passenger_ac_air_exchange_volumes` macro.

#### Overall function effectiveness

In general, a heating / cooling function's effectiveness depends both on its output temperature and its output volume. Taking both factors into account, the information of the previous sections can be condensed as follows:
- *F2* is (much) more effective than *F1*.
- For the same set of *A2*, *A3*, and *A4* settings, in a heating context, *F1*'s effectiveness in *engine-assisted* mode is *better* than the function's effectiveness in *A/C-based* mode.
- For the same set of *A2*, *A3*, and *A4* settings, in a cooling context, *F1*'s effectiveness in *A/C-based* mode is *better* than the function's effectiveness in *engine-assisted* mode.
- *A4*, when in *air recirculation* mode, while improving the output temperature factor, severely reduces the output volume factor, thus actually bringing about a net performance *decrease*.

Note that the above statements are oversimplifications and do not hold for every single (corner) case there is; the sole resource that can serve as a definitive source of information is the script itself.

#### Economy profile

Both functions (*F1* only when in *A/C-based* mode) feature a secondary operational mode—let's refer to it as a *profile* to avoid confusion—which, when in effect, causes the A/C unit to use *environmental* air as its heating or cooling agent, greatly enhancing its performance (and reducing its energy consumption—but that is subject to the engine and/or electrics scripts, thus falling outside of this modification's scope) as a consequence. This profile, also known as *free heating / cooling* in the real world, gets automatically applied when *A4* is in *fresh air* mode and either a) in a *heating* context, the environment happens (for whatever reason) to already be considerably *warmer* than the cabin, or b) in a *cooling* context, the environment is considerably *cooler* than the cabin. Once the aforementioned preconditions no longer hold, the function reverts to normal A/C-based operation.

Refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `ac_eco_mode_available` macro for further information.

#### Sounds

Use of the two functions can trigger playback of up to (save for button sounds) five different sounds: two per function (one being fan- and A/C-emitted) plus one allocated to (if present) the exterior A/C unit.

The volume of the fan-related ones among the sounds is affected by the corresponding function's output volume as well as the power supply (engine and battery state). The interior A/C sounds' volume is too affected by the function's output volume and power supply, as well as use of the economy profile—when the later is active, this group of sounds gets disabled—and use of *F3* (which is addressed in the next major section). Lastly, the exterior A/C sounds' volume depends on power supply and generally on which ones of all three A/C-based functions—*F1*, *F2* and *F3*, weighted differently—are in use; in other words, its volume gets maximized when all functions are active.

For further information, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `actualize_(driver|passenger|ext)_ac_sound` macros.

#### Inertia

TBD

#### Cabin heater coupling

TBD

#### Idle states

TBD

#### Reference of variables and constants

TBD