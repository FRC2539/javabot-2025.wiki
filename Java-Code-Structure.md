This page may at some point have some standards. For the 2025 season, we are using the following:

* Java Command Based WPILib framework
* Vendor Libraries
* Phoenix Swerve Generator
* Monologue (Probably)

Structure wise, generally try to avoid state machines unless really necessary. Commands should be the engine of state, and if you really need extra state, you can add it minimally.

A relatively good guide for command based Java in general is [this webpage](https://bovlb.github.io/frc-tips/commands/best-practices.html) by BoVLB.

In order to improve code modularity and make simulation much easier, we also use IO layers. Every physical mechanism is represented by an interface, and these are passed into the subsystem. This is very similar to the AdvantageKit IO system.
