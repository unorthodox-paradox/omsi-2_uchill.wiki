# Introduction

### Motivation

Upon testing the wonderful *MAN Stadtbusfamilie* add-on after its release in September 2016, I noticed that the vehicles' heating / cooling script suffered from a bug: Its driver's A/C function would cool the bus almost with the intensity of a refrigerator :stuck_out_tongue:. Since it was not the first time I was witnessing the particular bug, I decided to do myself a favor and fix it; *"this shouldn't take more than an hour"*, I thought. Little did I know that I would end up wasting roughly two months rewriting the entire damned thing, polishing and testing it over and over, until it felt good enough to me. Once that "milestone" had been achieved, I wondered whether it would be meaningful to contribute the resulting modification to the add-on's authors directly, or to just publish it for everyone to use. Eventually I chose to follow the later path, as the script is not particularly tightly coupled to the vehicles it was written for and could thus prove useful to other vehicle (modification) developers in the future.

### Performance consideration

This is a somewhat "performance-intensive" script, partially due to its complexity, but most importantly because of the extensive floating point arithmetic it performs. Therefore, if you decide to use it, you should expect experiencing a *mild* performance degradation (< 5 FPS). As this greatly depends on your hardware and environment (and formal benchmarking is hard, if not outright impossible in OMSI) I cannot be more specific.

### Disclaimer

I am neither a physicist, nor someone knowledgeable on the field of heating / cooling systems; in fact I am not even particularly bright at science / math in general (but even if I were, OMSI's not-so-great math support would still get in the way). The script is consequently based on common sense and empirical evidence at large, rather than backed by "hard" science. If you came here in search of something even remotely scientifically accurate, I must disappoint you—you visited the wrong HTTP resource.