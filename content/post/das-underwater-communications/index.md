---
title: "How a submarine cable can carry data in both directions"
summary: "The fiber senses sound. An electric current in the conductor creates a magnetic field. We tested the two paths in separate sea trials."
authors:
- admin
tags: ["Distributed acoustic sensing", "Underwater acoustic communication", "Submarine cables", "Ocean Internet of Things"]
categories:
- Research
date: "2026-06-29T00:00:00Z"
lastmod: "2026-12-14T09:00:00+08:00"
featured: false
draft: false
translationKey: das-underwater-communications
---

[中文版](/zh/post/das-underwater-communications/)

*This post was generated and revised by OpenAI’s ChatGPT using the public sources cited below.*

An underwater vehicle might send a long record of measurements to shore and get a short instruction back, such as “sample again a little farther east.” That difference in message size gave us room to try two different ways of using the same kind of submarine cable.

## What does the fiber pick up?

On 29 September 2020, we suspended a transducer from a boat on Mulan Lake. An armored cable lay on the lakebed. A distributed acoustic sensing (DAS) instrument on shore measured vibrations along the fiber. We published the [channel and noise measurements](/publication/zuo2021jsen/) the following year.

A hydrophone measures pressure at a point. The fiber responds to strain over a length of cable. Its response depends on the cable construction, how it sits on the bottom and how vibrations travel between adjacent sections.

Take two peaks in a received signal. One explanation is that sound traveled along two paths through the water. With a cable, a single reflection can also excite neighboring sections and leave several arrivals in the same channel. Water depth and range alone tell only part of the story when we estimate how long a signal will linger.

## Where the two rates came from

In August 2023, a boat near Zhoushan carried a submerged acoustic transmitter along several tracks near a cable. On shore, we recovered the transmitted data from light returning through the fiber. The uplink carried about **1,117 bps**.

In November, we tested the other direction. A modulated electric current in a cable conductor produced a varying magnetic field. A magnetometer suspended about 3 m above the cable picked up the signal. The downlink carried about **7.2 bps**.

Our [IEEE SENSORS 2024 paper](https://doi.org/10.1109/SENSORS60989.2024.10785216) reports both results. The boat supplied the sound source in one trial and a suspended magnetometer received the signal in the other. Testing both directions on a moving autonomous underwater vehicle would add a new question. As the vehicle changes altitude, how reliably can it still decode a command? Answering that would require matching each received message to the vehicle’s track and distance from the cable.

[Mulan Lake paper](https://doi.org/10.1109/JSEN.2021.3115581) · [Cable telemetry paper](/publication/yang2024sensors/) · [Related patent](/publication/patent-cn2026108852835/)
