### Definitions

Abbreviation | Meaning
------------ | -------
*GhE* | Greenhouse-like effect

### Introduction

The script simulates the [greenhouse](https://en.wikipedia.org/wiki/Greenhouse_effect#Real_greenhouses)-like effect that the sun has on the vehicle, that can cause the cabin's temperature to rise significantly during the warm hours of the day.

### Effectiveness

The following factors directly affect the function's intensity:
* The season: The factor peaks during the summer.
* The time of the day, that is, the sun's elevation angle: The factor peaks at midday.
* The weather: The factor peaks on clear days.
* The vehicle's velocity: The factor peaks when the vehicle is stationary.
* The opening state of windows and doors: The factor peaks when all of them are shut.

### Effect on other functions

When at its zenith, the GhE, by default, significantly reduces the cooling rate of *F1* (in AM) and *F2* (not accounting for either of them running in economy profile) and lowers their maximum cooling ability by a few degrees. Furthermore, the GhE (artificially) weakens, i.e., reduces, the rate of thermal loss occurring due to air exchange with the environment (because of an open window, for instance), occurring when the cabin is *warmer* than the environment.