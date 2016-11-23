From a high-level point of view, the script implements various heating and cooling aspects of the vehicle. Each such aspect—which will be referred to as a *heating / cooling function* henceforth—affects the vehicle's temperature in a specific way; that is, it contributes energy (positively- or negatively-signed "heat") at a particular rate. Thus, the overall temperature difference per frame is simply the summation of the "amounts of heat" supplied by all functions. The sign of the resulting sum, positive or negative, is what determines whether a heating or a cooling effect, respectively, is observed.

This chapter focuses on the most important ones among the functions, stating their respective purpose, discussing some of the factors affecting them, and providing practical examples and guidelines along the way.

### Active functions

*Active functions* are user-controlled, i.e., the user (virtual driver), has influence over. This section will specifically center around the functions of this kind that are to some extent controllable via the heating / cooling panel (extended by the cabin heaters controller which, for reasons unknown to me, always seems to be allocated an external "slot").

Active functions may have *attributes*—"sub-functions" (for lack of a better term, in the sense that they do not per se contribute heat) that modify the way the functions they are associated with operate. While on a technical level everything is of course interconnected at some degree, attributes' relationships with functions extend beyond that, being more "business contract-like", reaching closer to the physical realm. In more practical terms, attributes express (assumed) real-world, circuit-level couplings, rather than implicit or merely artificial script-level connections or dependencies. Functions and attributes have a *many-to-many* relationship. To confuse matters further, functions can themselves act as other functions' attributes.

A central function-related aspect that the script addresses extensively is the notion of *inertia*, which within this scope could be described as being the time required for a change in a function's state to become effective, or, perhaps better formulated, the time required for the function to bring about (observable) system-wide change. The reason why this is mentioned vaguely at this point is to serve as a subtle but general reminder to readers who might be concerned that a function is flawed simply because it induces no *instant* noticeable temperature change—worry not, it may take from seconds up to several minutes, depending on the context, for that to happen.

The screenshot below summarizes the functions and attributes that are to be discussed in this section; the (regular expression) notation `[FA]\d(\:\s\{F\d(,\sF\d)*\})?` in the boxes around the buttons is to be interpreted as *"the attribute or function identified by this digit acts as an attribute of these functions"*.

![heating-panel](http://i.imgur.com/ccyFCes.png)
Or equivalently using plain English:

Function or attribute | Name | Is attribute of | Remarks
--------------------- | ---- | --------------- | -------
A1 | Air dispensation mode | F1 | Not implemented / Does nothing
A2 | Temperature | F1 |
A3 | Fan speed | F1 |
A4 | Air circulation mode | F1, F2
F1 | Driver's A/C | F3 | Attribute of F3 only in vehicles having passenger air-conditioning
F2 | Passengers' A/C | F3 | Attribute of F3 only in vehicles having passenger air-conditioning
F3 | Humidity management | F5
F4 | Auxiliary heating | F5
F5 | Cabin heaters | F1, F2

#### Driver's A/C (F1)

As its name suggests, this function is responsible for heating or cooling the driver's compartment, and that alone. Consequently, its contribution to the overall cabin temperature (the script does not attempt to measure the temperature in the driver's area separately) is very small, almost negligible.

##### Operational mode

Depending on its controlling button's state, the function operates in two primary modes: *Engine-assisted* (button in "OFF" state) or *A/C-based* (button in "ON" state). The former employs a mixture of cool and engine-heated air, while the later supplies air whose temperature is regulated by a roof-mounted A/C unit (in vehicles not having one, the availability of a smaller, driver-dedicated imaginary one is assumed).

##### Output temperature

In *engine-assisted* mode, the temperature of the function's air output lies in the interval [t<sub>cool</sub>, t<sub>engine\*</sub>], depending directly on *A2*'s setting. The value of the "cool" lower bound is either equal to that of the environment, when *A4* is in *fresh air* (button in "OFF" state) mode, or that of the cabin, when *A4* is in *air recirculation* (button in "ON" state) mode. The starred upper bound implies that, regardless of the engine's temperature, the output temperature never rises above safety limits.

In *A/C-assisted* mode, the output temperature's interval is [t<sub>A/C-min</sub>, t<sub>A/C-max</sub>], depending likewise on *A2*. The minimum and maximum quantities in this case depend on several factors, including the A/C unit's effectiveness and the environmental temperature's departure from the A/C's *ideal* output temperature. *A4* plays a role in this operational mode as well: In *air recirculation* mode, the positive feedback loop occurring—the amount of air being processed during each frame is warmer or cooler than that the frame before, therefore easier to warm up or cool down further by spending the same amount of energy—allows the A/C to attain *better*, i.e., closer to the desired ideal, output temperatures than those it would achieve in the same context under *fresh air* mode.

##### Output air volume

The volume of the function's air output generally depends on *A3*'s setting. In *engine-assisted* mode, when *A4* is in *fresh air* mode, the output volume additionally depends on the vehicle's velocity; in all other cases it is velocity-independent. Furthermore, in *engine-assisted* mode the maximum achievable output volume is the same regardless of *A4*, while in *A/C-based* mode the maximum achievable output volume is considerably smaller when *A4* is in *air recirculation* mode than it is in *fresh air* mode.

##### Output humidity

The output's humidity, that is, the amount of water vapor "contained in" the air admitted into the vehicle's interior by the function (obviously) depends on the environmental humidity. It additionally varies based on the operational mode and *A4*'s setting: In *engine-assisted* mode and with *A4* being in *fresh air* mode, the output's humidity is equal to the environmental humidity; in all other cases it is a mere fraction thereof.

##### Overall effectiveness

TBD

##### Vars & Constants

TBD

#### Passengers' A/C

TBD

##### Output temperature

TBD

##### Output air volume

TBD

##### Output humidity

TBD

##### Overall effectiveness

TBD

##### Vars & Constants

TBD

##### A/C - Common

TBD

##### When LED blinks...

TBD

##### Cabin heater coupling

TBD

##### Eco mode

TBD

##### Start & Stop Delays

TBD

##### Sound volume

TBD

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