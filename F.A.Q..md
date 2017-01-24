#### Why aren't you providing complete, ready-to-use `xyz.bus` / `xyz-sound.cfg` files for the vehicles you have already authored an integration for?

While, arguably, doing so would render the installation less tedious, I decided against following that path, primarily in order to facilitate *UCHill*'s maintainability. These files tend to evolve rapidly upstream and I would thus be busy with constantly having to double-check to ensure my versions remain compatible with their upstream counterparts. Furthermore, it is quite a bit of work to get the sound configuration right (and I admittedly suck at it).

#### May I report bugs? How about constructive criticism?

Yes you may, although I will probably ignore you. Note that your chances of being heard increase proportionally to the time you have invested into testing the script—of course I cannot ask you to spend weeks like myself, but I would say that an hour of testing would be about the bare acceptable minimum. Above all, however, keep in mind that, for me, the script has reached a *good-enough* point, and frankly that is all that really matters.

For expressing criticism and having discussions about this modification in general, use the OMSI Forum [thread](http://omnibussimulator.de/forum).

For bug reporting use the project's [issue tracker](../issues), bearing the following in mind:
* State exactly what the problem is. Provide sufficient context too, including which functions you were using, for how long, under what conditions. If you have a workaround in mind or were able to identify the cause, do not hesitate including that information in your report as well.
* Include / link your [log](http://www.omnibussimulator.de/forum/index.php?page=Thread&postID=528952#post528952) and situation files; the latter can be obtained by saving the game (while the vehicle is *still* spawned) and opening the file at `<OMSI>\maps\<name of map you were on>\laststn.osn` with a text editor.
* Post in intelligible English or in German if need be; my German reading skills are adequate. For the love of god, refrain from posting auto-translated messages.
* Expect to be ignored—my time and patience are limited. Remember that *I* get to determine whether a bug is severe enough and deserves fixing or not. If I ignore you, don't be offended. I would encourage you to fix the bug yourself and submit your patch back to the community. I *may* then, if I consider your changes worthy and receive your permission, incorporate them in my next development iteration—if there ever is one—and credit you accordingly. If I don't, again, don't take it personally.
* See also: [Constructive feedback](http://www.omnibussimulator.de/forum/index.php?page=Thread&threadID=32898)

Here's an example of what I would consider to be a proper bug report:
>The cabin heaters are inefficient, even under non-extreme circumstances. I tested them on a clear winter day at around 11 am, during a full *X10* trip on *Berlin - X10*. The temperature outside was 2 °C and there were at all times more than 5 passengers on board. Doors were only opened when necessary and for no longer than ~5 minutes in total. Still, it never got warmer than ~10 °C inside. I tried increasing the value of the `xyz` constant to `0.351`, which appeared to resolve the issue.

Needless to say, I will most certainly disregard anything along the lines of:
>This all sucks and I demand help!

#### May I report issues regarding the documentation / wiki pages?

Yep, I will enthusiastically accept those! Whatever mistake you spot, be it missing punctuation, erroneous spelling or syntax, or a sentence making no sense at all, please let me know in an [issue](../issues).

#### Will you further advance the script? Do you have any concrete plans / ideas?

Chances are that I won't—I have already spent way too much time on this. Some of the following items used to be on my to-do list, others are merely a product of daydreaming:

Type | Impact | Effort | Description
---- | ------ | ------ | -----------
Feature | Major | Minor | Add mist window textures. Make them "wipe-able" on the outside, via the wiper script.
Feature | Major | Major | Implement truly automatic (klimatronic-like) panel.
Feature | Major | Major | Simulate errors and error-handling mechanisms.
Feature[<sup>1</sup>](#to_do_table_remark_1) | Major | Major | Render droplets of excess humidity being discarded from the cabin during dehumidification (the exit "pipe" is typically seen in the rear, close to the exhaust).
Feature | Major | Moderate | Have passengers complain when air recirculation is used for prolonged periods of time.
Feature | Moderate | Minor | Add heating / cooling panel night-map.
Feature[<sup>1</sup>](#to_do_table_remark_1) | Moderate | Minor | Have the VDV display proper icons (e.g. snowflake, sun) pertaining to each function, and only when the function is *actually active*, as per the revised variables.
Feature | Moderate | Major | Calculate the driver's and passengers' cabins' temperatures individually. Have the driver's and passengers' A/C functions operate based on / affect the former and latter, respectively. Have the VDV display them both.
Feature | Minor | Moderate | Functions should consume power and, therefore, affect fuel consumption, as well as the engine's performance.
Code improvement | Minor | Moderate | Improve consistency in variables' and constants' names. Especially the `xxx_min` / `xxx_max` kind of variables / constants should all be either *inclusive* or *non-inclusive*.
Code improvement | Minor | Major | Many parts of the script could benefit from optimization (more IF-ELSE control flow elements and probably variables -> less code being executed per frame -> slight performance boost (at the cost of having to maintain significantly more code)).
Bug | Minor | Moderate | The greenhouse effect's use of OMSI's `Envir_Brightness` is to some extent erroneous (see comment in `ghe_impact` macro).

<sup><a name="to_do_table_remark_1">1</a>: Refers to *MAN Stadtbusfamilie* add-on vehicles, which, initially, used to be those which *UCHill* exclusively targeted.</sup>

#### Why are you even publishing this crap on GitHub? Creating a repo for a handful of files—that's ridiculous!

Strange as it might sound, in spite of having been a coding enthusiast for a few years, I somehow managed to avoid using GitHub—any kind of source control really—to this day. This repo shall thus serve as my *Hello-GitHub-World*, so to speak. Plus, I happen to favor Markdown over BBCode. :wink:

#### Couldn't you have come up with a proper name? "UCHill* isn't even a proper acronym!

Indeed, I didn't put much effort into it; after all:
> There are 2 hard problems in computer science. The naming of things, cache invalidation and off-by-one errors.<br/>
> —[*<sub>PaulProgrammer @ SO</sub>*](https://stackoverflow.com/users/1168588/paulprogrammer)

Should you have a cool name proposal though, then, by all means, let me know!
