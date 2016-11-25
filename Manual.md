This chapter provides details on the functionality offered by the script, as well as usage and customization information.

## Functions

From a high-level perspective, the script implements various heating and cooling aspects of the vehicle. Each such aspect—which will be referred to as a *heating / cooling / humidity function* (or just *function*) henceforth—affects the vehicle's temperature and/or humidity in a specific way; specifically, it contributes energy (positively- or negatively-signed "heat") and/or humidity at a particular rate. Thus, the overall temperature and humidity difference per frame is simply the summation of the "amounts of heat / moisture" supplied by all functions. The sign of the resulting sum, positive or negative, is what determines whether a heating or a cooling effect, respectively, is observed.

This section focuses on the most important ones among the functions, stating their respective purpose, discussing some of the factors affecting them, and providing practical examples and guidelines along the way.

### Active functions

*Active functions* are user-controlled, i.e., functions which the user (virtual driver) can influence. This section will specifically center around the functions of this kind that are to some extent controllable via the heating / cooling panel (extended by the cabin heaters controller which, for reasons unknown to me, always seems to be allocated an external "slot").

Active functions may have *attributes*—"sub-functions" (for lack of a better term, in the sense that they do not per se contribute heat) that modify the way the functions they are associated with operate. While on a technical level everything is of course interconnected at some degree, attributes' relationships with functions extend beyond that, being more "business contract-like", reaching closer to the physical realm. In more practical terms, attributes express (assumed) real-world, circuit-level couplings, rather than implicit or merely artificial script-level connections or dependencies. Functions and attributes have a *many-to-many* relationship. To confuse matters further, functions can themselves act as other functions' attributes.

A central function-related aspect that the script addresses extensively is the notion of *inertia*, which within this scope could be described as being the time required for a change in a function's state to become effective, or, perhaps better formulated, the time required for the function to bring about (observable) system-wide change. The reason why this is mentioned vaguely at this point is to serve as a subtle but general reminder to readers who might be concerned that a function is flawed simply because it induces no *instant* noticeable temperature change—worry not, it may take from seconds up to several minutes, depending on the context, for that to happen.

The screenshot below summarizes the functions and attributes that are to be discussed in this section; the (regular expression) notation `[FA]\d(\:\s\{F\d(,\sF\d)*\})?` in the bordered boxes enclosing the buttons is to be interpreted as *"the attribute or function identified by this digit acts as an attribute of these functions"*.

![heating-panel](http://i.imgur.com/ccyFCes.png)
Or equivalently using plain English:

Function or attribute | Name | Attribute of
--------------------- | ---- | ---------------
*A1*<sup>[1](#function-table-remark-1)</sup> | Air dispensation mode | *F1*
*A2* | Temperature | *F1*
*A3* | Fan speed | *F1*
*A4* | Air circulation mode | *F1*, *F2*
*F1* | Driver's A/C | *F3*<sup>[2](#function-table-remark-2)</sup>
*F2*<sup>[2](#function-table-remark-2)</sup> | Passengers' A/C | *F3*<sup>[2](#function-table-remark-2)</sup>
*F3* | Humidity management | *F5*
*F4* | Auxiliary heating | *F5*
*F5* | Cabin heaters | *F1*, *F2*<sup>[2](#function-table-remark-2)</sup>

<sub><a name="function-table-remark-1">1</a>: Not implemented - does nothing.</sub><br/>
<sub><a name="function-table-remark-2">2</a>: Only in vehicles having a roof-mounted A/C unit.</sub>

#### Driver's and passengers' A/C

The script implements three, or for clarity's sake, one *purely* and two *partially* A/C-based functions. Two of them, the *driver's* and *passengers' A/C* (labeled *F1*, *F2* respectively in the function overview given earlier), have much in common, and will therefore be discussed jointly in this section. As already hinted, the *A/C* component of the functions' names is not to be interpreted as the function necessarily being dependent on / using an actual A/C unit at all times.

*F1*, as suggested by its name, is responsible for heating and cooling the driver's compartment, and that alone. Consequently, its contribution to the overall cabin temperature (the script does not attempt to measure the temperature in the driver's area separately) is almost negligibly small. *F2* is responsible for heating and cooling the main cabin area that the passengers occupy, and is only usable in vehicles featuring a roof-mounted A/C unit.

##### Operational mode

Depending on its controlling button's state, *F1* operates in two primary modes: *Engine-assisted* (button in "OFF" state) or *A/C-based* (button in "ON" state). The former employs a mixture of cool and engine-heated air, while the later supplies air whose temperature is regulated by the roof-mounted A/C unit (in vehicles not having one, the availability of a smaller, driver-dedicated imaginary one is assumed).

*F2* has no operational mode, in the sense that it is unconditionally A/C-based.

##### Output temperature - *F1*

In *engine-assisted* mode, the temperature of the function's air output lies in the interval [t<sub>cool</sub>, t<sub>engine\*</sub>], depending directly on *A2*'s setting. The value of the "cool" lower bound is either equal to that of the environment, when *A4* is in *fresh air* (button in "OFF" state) mode, or that of the cabin, when *A4* is in *air recirculation* (button in "ON" state) mode. The starred upper bound implies that, regardless of the engine's temperature, the output temperature never rises above safety limits.

In *A/C-assisted* mode, the output temperature's interval is [t<sub>A/C-min</sub>, t<sub>A/C-max</sub>], depending likewise on *A2*. The minimum and maximum quantities in this case depend on several factors, including the A/C unit's effectiveness and the environmental temperature's departure from the A/C's *ideal* output temperature represented by *A2*'s setting. *A4* plays a role in this operational mode as well: In *air recirculation* mode, the positive feedback loop occurring—the amount of air being processed during each frame is warmer or cooler than that the frame before, therefore being easier to warm up or cool down further by spending the same amount of energy—allows the A/C to attain *better*, i.e., closer to the desired ideal, output temperatures than those it would achieve in the same context under *fresh air* mode.

For details on how the output temperature is determined, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `calculate_driver_ac_temps` macro.

##### Output temperature - *F2*

*F2*'s output temperature depends on the same factors as *F1*'s output temperature in *A/C-assisted* mode, except for *A2*, the setting of which does not affect it. Specifically, depending on the context—heating or cooling—, the output temperature is based on a predefined constant "baseline", i.e., a specific *ideal* heating / cooling temperature, rather than *A2*'s setting.

For details on how the output temperature is determined, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `calculate_passenger_ac_temps` macro.

##### Output volume - *F1*

The volume of *F1*'s air output generally depends on *A3*'s setting. In *engine-assisted* mode, when *A4* is in *fresh air* mode, the output volume additionally depends on the vehicle's velocity; in all other cases it is velocity-independent. Furthermore, in *engine-assisted* mode the maximum achievable output volume is the same regardless of *A4*, while in *A/C-based* mode the maximum achievable output volume is considerably smaller when *A4* is in *air recirculation* mode than it is in *fresh air* mode.

For details on how the output volume is determined, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `calculate_driver_ac_air_exchange_volumes` macro.

##### Output volume - *F2*

*F2*'s output volume depends on the same factors as *F1*'s output volume in *A/C-assisted* mode, except for *A3*, the setting of which does not affect it.

For details on how the output volume is determined, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `calculate_passenger_ac_air_exchange_volumes` macro.

##### Output humidity volume - *F1*

The humidity of *F1*'s air output, that is, the volume of water vapor "contained in" the air admitted into the vehicle's interior by the function (obviously) depends on the environmental humidity. It additionally varies based on the operational mode and *A4*'s setting as follows: In *engine-assisted* mode and with *A4* being in *fresh air* mode, the output's humidity is equal to the environmental humidity; in all other cases it is a mere fraction thereof.

For details on how the output humidity volume is determined, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `calculate_driver_ac_air_exchange_volumes` macro.

##### Output humidity volume - *F2*

*F2*'s output humidity volume depends on the same factors as *F1*'s output humidity volume in *A/C-assisted* mode.

For details on how the output humidity volume is determined, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `calculate_passenger_ac_air_exchange_volumes` macro.

##### Overall function effectiveness

In general, a heating / cooling function's effectiveness depends both on its output temperature and its output volume. Taking both factors into account, the information of the previous sections can be condensed as follows:
- *F2* is (much) more effective than *F1*.
- For the same set of *A2*, *A3*, and *A4* settings, in a heating context, *F1*'s effectiveness in *engine-assisted* mode is *better* than the function's effectiveness in *A/C-based* mode.
- For the same set of *A2*, *A3*, and *A4* settings, in a cooling context, *F1*'s effectiveness in *A/C-based* mode is *better* than the function's effectiveness in *engine-assisted* mode.
- *A4*, when in *air recirculation* mode, while improving the output temperature factor, severely reduces the output volume factor, thus actually bringing about a net performance *decrease*.

Note that the above statements are oversimplifications and do not hold for every single (corner) case there is; the sole resource that can serve as a definitive source of information is the script itself.

##### Economy profile

Both functions (*F1* only when in *A/C-based* mode) feature a secondary operational mode—let's refer to it as a *profile* to avoid confusion—which, when in effect, causes the A/C unit to use *environmental* air as its heating or cooling agent, greatly enhancing its performance (and reducing its energy consumption—but that is subject to the engine and/or electrics scripts, thus falling outside of this modification's scope) as a consequence. This profile, also known as *free heating / cooling* in the real world, gets automatically applied when *A4* is in *fresh air* mode and either a) in a *heating* context, the environment happens (for whatever reason) to already be considerably *warmer* than the cabin, or b) in a *cooling* context, the environment is considerably *cooler* than the cabin. Once the aforementioned preconditions no longer hold, the function reverts to normal A/C-based operation.

Refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `ac_eco_mode_available` macro for further information.

##### Sounds

Use of the two functions can trigger playback of up to five different sounds (save for button sounds):
- *F1*'s *fan* and *interior A/C* sounds;
- *F2*'s *fan* and *interior A/C* sounds;
- (if present) the *exterior A/C unit's* sound.

Factors affecting the volume of the fan-related sounds include:
- The function's *output volume*.
- Engine state: *Unless* running, fan sounds are reduced to a minimum or zeroed, depending on the particular function and *A4*.
- Battery electricity supply: When insufficient, fan sounds are disabled.

The volume of the interior A/C sounds is affected by:
- The function's *output volume*.
- Engine state and battery electricity supply: When insufficient, the sounds are disabled.
- Use of the economy profile: When effective, the sounds are disabled.
- Use of *F3* (discussed in the next major section).

The exterior A/C unit's sounds' volume is affected by:
- Engine state and battery electricity supply, as above.
- How many of the three A/C-based functions (weighted differently) are in use, i.e., the sound volume is maximum when *F1*, *F2* and *F3* are all active.

For further information, refer to the [script's](../../blob/master/Vehicles/MAN_NL_NG_263/Script/heizung_up.osc) `actualize_(driver|passenger|ext)_ac_sound` macros.

#### Inertia



#### Humidity management

TBD

#### Auxiliary heating

TBD

#### Cabin heaters

TBD

### Passive functions

TBD

#### Greenhouse effect

TBD

#### Window misting effect

TBD

### Common use cases

TBD