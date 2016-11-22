#### Function enhancements

The effectiveness and the start / stop preconditions of all major functions (air-conditioning, cabin heaters, etc.) have been reworked so as to feel more realistic.

#### Sound hooks

Sound hooks pertaining to all major functions have been introduced. Note that you will still have to install sound files of your choosing yourself and couple them with the provided hooks in the sound configuration file of the vehicle you are modding, in order for them to become audible. An example `sound_xxx.cfg` excerpt is given in the [installation](https://github.com/unorthodox-paradox/omsi_2_man_stadtbusfamilie_heating_cooling_script/wiki/2.-Installation#sound-integration-example) chapter.

#### Window misting hooks

Hooks expressing the degree of window fogging on the outside and inside, based on temperature and humidity, have been added. Like the sound-related variables, these are merely hooks, meaning that you will have to provide and integrate your own fog textures to see the feature in action.

#### Greenhouse-like effect

The cabin can get considerably warmer than its environment, depending on factors such as the time of the day and the season.

#### Humidity management

Vehicles featuring passenger air-conditioning now provide semi-automated humidity management facilities assisting in maintaining the cabin's level of humidity within (marginally) comfortable limits.

#### Structural script changes

The script has received a major refactoring in an effort to increase its modularity. The documentation coverage has slightly improved as well. This is of course more of a developer aid, than a tangible end-user feature.