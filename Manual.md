This chapter provides details on the functionality offered by the script, as well as usage and customization information.

It should be noted that, while effort has been put into making the discussion of each topic reasonably comprehensive, the script and its accompanying files remain the sole definitive source of information at all times. Formulated otherwise, this page and its linked ones are *not* destined to cover every detail and corner case there is, simply because, if this were the case, the resulting documentation would be harder to decipher than the script itself.

Terminology note: The recurring phrase *"(when) in a heating / cooling / dehumidification / humidification context..."* is to be interpreted as *"in a situation where a heating / cooling / dehumidification / humidification effect is desired (more than anything else, i.e., being the user's first priority), then..."*.

### Functions

From a high-level perspective, the script implements various heating and cooling aspects of the vehicle. Each such aspect—which will be referred to as a *heating / cooling / humidity function* (or just *function*) henceforth—affects the vehicle's temperature and/or humidity in a specific way; specifically, it contributes energy (positively- or negatively-signed "heat") and/or humidity at a particular rate. Thus, the overall temperature and humidity difference per frame is simply the summation of the "amounts of heat / moisture" supplied by all functions. The sign of the resulting sum, positive or negative, is what determines whether a heating or a cooling effect, respectively, is observed.

This section focuses on the most important ones among the functions, stating their respective purpose, discussing some of the factors affecting them, and providing practical examples and guidelines along the way.

#### Active functions

*Active functions* are user-controlled, i.e., functions which the user (virtual driver) can influence. This section will specifically center around the functions of this kind that are to some extent controllable via the heating / cooling panel (extended by the cabin heaters controller which, for reasons unknown to me, always seems to be allocated an external "slot").

Active functions may have *attributes*—"sub-functions" (for lack of a better term, in the sense that they do not per se contribute heat) that modify the way the functions they are associated with operate. While on a technical level everything is of course interconnected at some degree, attributes' relationships with functions extend beyond that, being more "business contract-like", reaching closer to the physical realm. In more practical terms, attributes express (assumed) real-world, circuit-level couplings, rather than implicit or merely artificial script-level connections or dependencies. Functions and attributes have a *many-to-many* relationship. To confuse matters further, functions can themselves act as other functions' attributes.

A central function-related aspect that the script addresses extensively is the notion of *inertia*, which within this scope could be described as being the time required for a change in a function's state to become effective, or, perhaps better formulated, the time required for the function to bring about (observable) system-wide change. The reason why this is mentioned vaguely at this point is to serve as a subtle but general reminder to readers who might be concerned that a function is flawed simply because it induces no *instant* noticeable temperature change—worry not, it may take from seconds up to several minutes, depending on the context, for that to happen.

##### Overview

The screenshot below summarizes the functions and attributes that are to be discussed in this section; the (regular expression) notation `[FA]\d(\:\s\{F\d(,\sF\d)*\})?` in the bordered boxes enclosing the buttons is to be interpreted as *"the attribute or function identified by this digit acts as an attribute of these functions"*.

![heating-panel](http://i.imgur.com/ikvyusw.png)

The next table summarizes the same information, also providing links to each active function's dedicated documentation page (attributes or functions acting as attributes have no pages of their own but are instead covered in the sections of the functions *they act upon*).

Function or attribute | Name | Attribute of
--------------------- | ---- | ---------------
*A1*<sup>[1](#function-table-remark-1)</sup> | Air dispensation mode | *F1*
*A2* | Temperature | *F1*
*A3* | Fan speed | *F1*
*A4* | Air circulation mode | *F1*, *F2*
*F1* | [Driver's A/C](./Driver's-and-passengers'-A-C) | *F3*<sup>[2](#function-table-remark-2)</sup>
*F2*<sup>[2](#function-table-remark-2)</sup> | [Passengers' A/C](./Driver's-and-passengers'-A-C) | *F3*<sup>[2](#function-table-remark-2)</sup>
*F3* | [Humidity management](./Humidity-management) | *F5*<sup>[3](#function-table-remark-3)</sup>
*F4* | [Auxiliary heating](./Auxiliary-heating) | *F5*
*F5* | [Cabin heaters](./Cabin-heaters) | *F1*, *F2*<sup>[2](#function-table-remark-2)</sup>, *F4*<sup>[3](#function-table-remark-3)</sup>

<sub><a name="function-table-remark-1">1</a>: Not implemented - does nothing.</sub><br/>
<sub><a name="function-table-remark-2">2</a>: Only in vehicles having a roof-mounted A/C unit.</sub><br/>
<sub><a name="function-table-remark-3">3</a>: Only in vehicles without a roof-mounted A/C unit.</sub>

#### Passive functions

TBD

##### Greenhouse effect

TBD

#### Miscellaneous functionality

TBD

##### Window misting effect

TBD

### Common use cases

TBD