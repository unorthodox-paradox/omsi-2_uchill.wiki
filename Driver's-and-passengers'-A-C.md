### Abbreviation definitions

- *F1*, *A1*, ... : Function and attribute labels, as per the [overview](./Manual#overview)
- *EM* : *Engine-assisted mode*, an *operational mode* (see below) of F1.
- *AM* : *A/C-based mode*, another operational mode of F1.
- *FM* : *Fresh air mode*, a *setting* of A4.
- *RM* : *Air recirculation mode*, another setting of A4.

### Introduction

The script implements three, or for clarity's sake, one *unconditionally* and two *conditionally* A/C-based functions. Two of them, the *driver's* and *passengers' A/C*, have much in common, and will therefore be discussed jointly in this section. As already hinted, the *A/C* component of the functions' names is not to be interpreted as the function necessarily being dependent on / using an actual A/C unit at all times.

F1, as suggested by its name, is responsible for heating and cooling the driver's compartment, and that alone. Consequently, its contribution to the overall cabin temperature—the script does not attempt to measure the temperature in the driver's area separately—is almost negligibly small. F2 is responsible for heating and cooling the main cabin area that the passengers occupy, and is only usable in vehicles featuring a roof-mounted A/C unit.

### Operational mode

Depending on its controlling button's state, F1 operates in two primary modes: *EM* (button in "OFF" state) or *AM* (button in "ON" state). The former employs a mixture of cool and engine-heated air, while the later supplies air whose temperature is regulated by the roof-mounted A/C unit (in vehicles not having one, the availability of a smaller, driver-dedicated imaginary one is assumed).

F2 has no such operational mode, as it is always backed by the exterior A/C unit.

### Output temperature - Driver's A/C

In EM, the temperature of the function's air output lies in the interval [t<sub>cool</sub>, t<sub>engine\*</sub>], depending directly on *A2*'s setting. The value of the "cool" lower bound is either equal to that of the environment, when A4 is in *FM* (button in "OFF" state), or that of the cabin, when A4 is in *RM* (button in "ON" state). The starred upper bound implies that, regardless of the engine's temperature, the output temperature never rises above safety limits.

In AM, the output temperature's interval likewise depends on A2, with its minimum and maximum values in this case varying based on several factors, including the A/C unit's effectiveness and the environmental temperature's departure from the A/C's *ideal* output temperature represented by A2's setting. A4 plays a role in this operational mode as well: In RM, the positive feedback loop occurring—the amount of air being processed during each frame is warmer or cooler than that the frame before, therefore being easier to warm up or cool down further by spending the same amount of energy—allows the A/C to attain *better*, i.e., closer to the desired ideal, output temperatures than those it would achieve in the same context under FM.

### Output temperature - Passengers' A/C

F2's output temperature depends on the same factors as F1's output temperature in A/C-based mode, except for A2, the setting of which does not affect it. Specifically, depending on the context—heating or cooling—, the output temperature is based on a predefined constant "baseline", i.e., a specific *ideal* heating / cooling temperature, rather than A2's setting.

### Output volume - Driver's A/C

The volume of F1's air output generally depends on A3's setting. In engine-assisted mode, when A4 is in FM, the output volume additionally depends on the vehicle's velocity; in all other cases it is velocity-independent. Furthermore, in EM the maximum achievable output volume is the same regardless of A4, while in AM the maximum achievable output volume is considerably smaller when A4 is in RM than it is in FM.

### Output volume - Passengers' A/C

F2's output volume depends on the same factors as F1's output volume in A/C-based mode, except for A3, the setting of which does not affect it.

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

Both functions (F1 only when in AM mode) feature a secondary operational mode—let's refer to it as a *profile* to avoid confusion—which, when in effect, causes the A/C unit to use *environmental* air as its heating or cooling agent, greatly enhancing its performance (and, at least in the real world, reducing its energy consumption—but that is subject to the engine and/or electrics scripts, thus falling outside of this modification's scope) as a consequence. This profile, also known as *free heating / cooling*, gets automatically applied when A4 is set to FM and either a) in a *heating* context, the environment happens (for whatever reason) to already be considerably *warmer* than the cabin, or b) in a *cooling* context, the environment is considerably *cooler* than the cabin. Once the aforementioned preconditions no longer hold, the function reverts to normal A/C-based operation.

### Sounds

Use of the two functions can trigger playback of up to (save for button sounds) five different sounds: two per function (one being fan- and one A/C-emitted) plus one allocated to (if present) the exterior A/C unit.

The volume of the fan-related ones among the sounds is affected by the corresponding function's output volume as well as the power supply (engine and battery state). The interior A/C sounds' volume is too affected by the function's output volume and power supply, as well as use of the economy profile—when the later is active, this group of sounds gets disabled—and use of *[F3](./Humidity-management)* (not covered on this page). Lastly, the exterior A/C sounds' volume depends on power supply and generally on which ones of all three A/C-based functions—F1, F2 and F3, weighted differently—are in use; in other words, its volume gets maximized when all functions are active.

### Inertia

TBD

### Cabin heater coupling

TBD

### Idle states

TBD

### Reference of variables and constants

TBD