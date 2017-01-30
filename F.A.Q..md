#### Why aren't you providing complete, ready-to-use `xyz.bus` / `xyz-sound.cfg` files for the vehicles you have already authored an integration for?

While, arguably, doing so would render the installation less tedious, I decided against following that path, primarily in order to facilitate UCHill's maintainability. These files tend to evolve rapidly upstream and I would thus be kept busy with constantly having to double-check that my versions of them are still compatible with their upstream counterparts. Furthermore, it is quite a bit of work to get the sound configuration right (and I admittedly suck at it).

#### May I report bugs? How about constructive criticism?

Yes you may, although I will probably ignore you. Note that your chances of being heard increase proportionally to the time you have invested into testing the script—of course I cannot ask you to spend weeks like myself, but I would say that an hour of testing would be about the bare acceptable minimum. Above all, however, keep in mind that, for me, the script has reached a *good-enough* point, and frankly that is all that really matters.

For expressing criticism and generally for having discussions about this modification, use the OMSI Forum [thread](http://www.omnibussimulator.de/forum/index.php?page=Thread&threadID=42426).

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

[Ideas](https://github.com/unorthodox-paradox/omsi-2_uchill/issues?q=is%3Aopen+is%3Aissue+label%3Aidea) I have plenty, it is time I lack. So chances are that I won't—at least not in the foreseeable future.

#### Why are you even publishing this crap on GitHub? Creating a repo for a handful of files—that's ridiculous!

Strange as it might sound, in spite of having been a coding enthusiast for a few years, I somehow managed to avoid using GitHub—any kind of source control really—to this day. This repo shall thus serve as my *Hello-GitHub-World*, so to speak. Plus, I happen to favor Markdown over BBCode. :wink:

#### Couldn't you have come up with a proper name? "UCHill" isn't even a proper acronym!

Indeed, I didn't put much effort into it; after all:
> There are 2 hard problems in computer science. The naming of things, cache invalidation and off-by-one errors.<br/>
> —[*<sub>PaulProgrammer @ SO</sub>*](https://stackoverflow.com/users/1168588/paulprogrammer)

Should you have a cool name proposal though, then, by all means, let me know!
