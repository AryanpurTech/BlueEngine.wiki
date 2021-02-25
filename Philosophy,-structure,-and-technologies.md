## Philosophy

The philosophy is always to bring as much ease of use and flexibility as possible. Anything done with the engine, the changes made, the features added, e.t.c. are all made to be as easy-to-use and as flexible as possible for everyone to have a peace of mind when using. Doing graphics shouldn't be hard even at such low level right?

For most people, use cases differ. Frameworks such as Blue Engine require a lot of patience, practice, and know-how to deal with. They're mostly not ideal for people who are in a hurry for product shipment. For those, we'd recommend using an already built and fully working engines.

## Structure

The source code is structured to have a common place for every progress of the engine. We do took a bit of idea from structures of C/C++ projects for organizing the source code. And thus, all the `structs`, `types`, e.t.c. are all under `definitions.rs` file. This file also specify if a part will be public for other crate use or not.

Methods code live under `creation.rs` file. The target classes will be taken from the definitions file.

And other misc parts like camera, window, render, e.t.c. will each have their own files for custom and clean progress and not interference with others.

## Technologies used

We try to use standard library as much as possible, but some parts are too much to write, or not possible within the bounds of standard library such as windowing, rendering APIs, e.t.c. For these, we use crates that already provide those. Even if a need for an external crate rises, we try as much as possible to ensure cross-platform portability, ease of use, as lightweight as possible, and to not be a roadblock for development and use.

The technologies used as of now, can be viewed on the `cargo.toml` file in the root directory under `dependencies` section.