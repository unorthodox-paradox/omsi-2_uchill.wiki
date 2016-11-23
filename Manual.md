From a high-level point of view, the script implements various heating and cooling aspects of the vehicle. Each such aspect—which will be referred to as a *heating / cooling function* henceforth—affects the vehicle's temperature in a specific way; that is, it contributes energy (positively- or negatively-signed "heat") at a particular rate. Thus, the overall temperature difference per frame is simply the summation of the "amounts of heat" supplied by all functions. The sign of the resulting sum, positive or negative, is what determines whether a heating or a cooling effect, respectively, is observed.

This chapter focuses on the most important ones among the functions, explaining their purpose, discussing some of the factors affecting them, and providing practical examples and guidelines along the way.

### Active functions

*Active functions* are user-controlled, i.e., the user (virtual driver), has influence over. This section will specifically center around the functions of this kind that are to some extent controllable via the heating / cooling panel (extended by the cabin heaters controller which, for reasons unknown to me, always seems to be allocated an external "slot").

Active functions may have *attributes*—"sub-functions" (for lack of a better term, in the sense that they do not per se contribute heat) that modify the way the functions they are associated with operate. While on a technical level everything is of course interconnected at some degree, attributes' relationships with functions extend beyond that, being more "business contract-like", reaching closer to the physical realm. Functions and attributes have a *many-to-many* relationship.

A central function-related aspect that the script addresses extensively is that of *inertia*, which within this scope could be generally described as being the time required for a change in a function's state to become effective, thus observable. The reason why this is mentioned vaguely at this point is to serve as a subtle but general reminder to readers who might be concerned that a function is flawed simply because it induces no *instant* noticeable temperature change—worry not, it may take from seconds up to several minutes, depending on the context, for that to happen.

The screenshot below summarizes the functions and attributes that are to be discussed in this section; the notation *F<sub>x</sub>-A<sub>y</sub>* is to be interpreted as *"the attribute Y pertaining to function X"*.

![heating-panel](http://i.imgur.com/zskOxsr.png)

#### Driver's air-conditioning

#### Passengers' air-conditioning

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