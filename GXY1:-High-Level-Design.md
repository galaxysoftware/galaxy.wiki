# Logline

The galaxy project aims to use idiomatic modern C++ and it's features (inc. exceptions, templates) to create a highly concurrent 3D game engine.

# Motivation

The reason why is as an attempt to prove that what appears to be the current standard of games technology isn't the way it is out of necessity.

## C++, not C.

Big programs take a long time to write. The products that succeed are honed by many generations of developers across at least a single company. Some game engines that fall into this pattern can have their origins traced back 20 years or so. Examples include:

* Source (2004) came from GoldSrc (1998) which came from the Quake engine (1996),
* UE4 (current) traces back to UE1 (1998),
* IW engine (current) traces back to the Quake 3 engine (1999),
* The current CryEngine began life as a v1 in Far Cry (2004).

More of these can be found in [this presentation](https://prezi.com/euj_kenhdtwr/timeline-of-game-engines-since-1996/).

A common pattern across this engine's is that they all start life as C. It is only recently, maybe, that the projects have been called "C++". Reasons for doing this are more cultural than technological, as quoted by Mike Acton in ["Data-Orientated Design and C++" @ 1:23:59](https://www.youtube.com/watch?v=rX0ItVEVjHc): they write C++ because that's what the people coming for jobs expect. C++ used in these contexts falls more into the "C with classes" approach, features are quickly banned for performance reasons. Exceptions and templates normally being the first to take the cut.

Now there's nothing wrong with this. Great software has been written in C and compiled with `g++`. But it is the underlying principle that pushes this project that a game engine can be written from the ground up in modern C++, as is C++ was totally independent from C. There is no belief that this would be better or worse, but just that it can be done.

### Concurrency

A side-effect of the old codebases is they come from a single-threaded era. The code is entrenched in design patterns that were fine but are a hindrance to multi-threading: global variables, statics, mutable data-structures. Game engine's are classically mostly single-threaded for these reasons (an oft seen pattern is: 1 thread for rendering, 1 for updating, 1 for networking and 1 for audio).

By designing the engine from the ground up with a strong emphases on concurrent execution this patterns are avoidable. Design for the Galaxy engine will heed [Amdahl's Law](https://en.wikipedia.org/wiki/Amdahl's_law) and look for almost perfect concurrency to see an almost linear performance across more cores.

## Reliability

Games have the worst deadlines of almost all software. They are tightly coupled with massive marketing schemes, physical production lines, brick and mortar shops and other billion dollar companies. A game must release when it was decided upon, bugs and warts and all.

This is a problem for one reason: deadlines are impossible to meet. For a product to be great it must be released when it is ready. This is the core mantra that Valve used to release almost exclusively critically acclaimed games (although it is not without it's own issues).

So, if a deadline was reached earlier than required you would expect an unfinished game, content-wise. This doesn't seem to be what happens if you look at the state of triple A games on release day 1. They are content complete and they are completely filled with bugs.

The conclusion reached by this author is that the management team knows full well they are not going to be ready in time and so they prioritise the content. They know they can release a buggy game and fix it later thanks to the wonders of the Internet (something that was not possible when your game had to be printed to an N64 cartridge). What's worse is the backlash for doing this is lessening. Consumers are becoming accepting that the £60 they dropped on pre-ordering a game is going to arrive broken. This feeds the cycle and so the game companies will continue to push out more often and less complete to make more money.

Galaxy will adopt the Valve mentality of: it is ready when it's finished. This being an extra-curricular activity by the developers, who have full-time jobs, this is a luxury that is affordable. To mock being in a more corporate climate Galaxy will also apply this mentality not just to the finished product, but to every feature.

No feature gets merged into the product until it is complete, bug free (as far as a comprehensive test suite has proved) and does not negatively affect performance.

# Design Outline

At it's core, the galaxy engine will be an implementation of the [entity component system](https://en.wikipedia.org/wiki/Entity_component_system) design pattern. Each system will have a well defined entry point for a component. An single iteration of a system will involve invoking this entry point for each valid component. Each of these interactions are totally separate and therefore each one is seen as a concurrent task. This remains true across many systems (but not all! See below).

The entity's exist as a way of grouping related components that can be used be any component or system. It is likely that the entity's will be stored in multiple ways so that each different system can access the components they want in the most efficient way.

## Mutable and constant systems.
