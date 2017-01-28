### 1.1.1
&#160;&#160;&#160;&#160;*<sup>01.2017</sup>*

#### Bug fixes

* [MAN Stadtbusfamilie integration fails due to unsatisfied variable dependencies in sound file](https://github.com/unorthodox-paradox/omsi-2_uchill/issues/17)

#### Miscellaneous

* Minor documentation typo corrections.

***

### 1.1.0
&#160;&#160;&#160;&#160;*<sup>12.2016 - 01.2017</sup>*

#### Features

* Introduced a thin adapter layer responsible for implementing vehicle-specific integration logic; the main script is now fully vehicle-independent. Added a complementary script providing said layer for *MAN Stadtbusfamilie*
vehicles.

#### Improvements

* Driver's A/C no longer affects engine temperature unless operating in engine-assisted mode.
* Intensity of cabin heater post-deactivation radiation effect reduced.
* Auxheat effectiveness increased.
* Greenhouse effect changes:
    * Improved insolation calculation.
    * Removed (the somewhat superfluous and certainly erroneous) month and velocity factors.
    * Significantly reduced velocity and window / door factors.
* The auxheat no longer updates the engine's temperature, as this is normally the job of the engine and/or the adapter script.
* A/C-based (de)humidification rates improved.

#### Bug fixes

* [F3 in AM, MS-AP does not stop](https://github.com/unorthodox-paradox/omsi-2_uchill/issues/13)

#### Miscellaneous

* Created separate "library-like" script for functionality potentially reusable beyond *UCHill*.
* Considerable changes in directory structure; the modification is now to reside within the generic `<OMSI>\Scripts` directory, rather than in the script directory of every host vehicle.
* Moved *MAN Stadtbusfamilie* integration-specific installation instructions to standalone file.
* Project and repository renamed to reflect the fact that the modification no longer specifically targets the *MAN Stadtbusfamilie* add-on.
* Significant documentation restructuring.
* Names of several variables and constants changed to better reflect their purpose.

***

### 1.0.1
&#160;&#160;&#160;&#160;*<sup>01.2017</sup>*

#### Miscellaneous

* Moved changelog from script header to this page.
* Migrated most of the wiki pages into the `docs` directory for reasons of maintainability.

***

### 1.0.0
&#160;&#160;&#160;&#160;*<sup>10.2016 - 11.2016</sup>*

#### Features

* Implemented greenhouse-like effect.
* Implemented humidity management.
* Implemented window misting effect (hooks).
* Added basic auxiliary heating support.<br/>
Partial credit: *M+R*, *Morphi*, for their respective MAN NL/NG, MB O530(G) heating / cooling scripts.
* Equipped driver's and passengers' A/C with an eco-heating/-cooling profile.

#### Improvements

* A/C output temperatures, air volume rates and operational preconditions sanitized and refined.<br/>
Partial credit: *M+R*, *Morphi*, for their respective MAN NL/NG, MB O530(G) heating / cooling scripts.
* Re-implemented existing sound hooks and added some more.
* Heating / cooling panel's buttons' LED conditions reworked.
* Maximum cabin humidity capped to sensible value.
* Added a pre-heating/-cooling state to driver's and passengers' A/C.
* Added gradual temperature and volume adjustment support to most functions.
* Greenhouse effect reworked to accommodate for losses.
* Air circulation controller's LED now blinks when in the OFF state, i.e., in fresh-air mode, and any A/C-based heating / cooling functions are idle.

#### Miscellaneous

* Debug constants added.
* Split `cabinair_frame` into several macros.
* Extracted (almost) all constant literals to const-file.
* Documented most macros.
* Removed unused variables and constants.
* Reformatted script file and replaced all of its tabs with spaces.