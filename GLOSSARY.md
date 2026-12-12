# baseball-sim

A baseball simulation whose core is a watchable game; league and franchise play are optional layers on top. This glossary is the project's canonical domain vocabulary — design discussion and code use these terms, not their avoid-list synonyms.

## Language

**Sim**:
The authoritative engine that plays a baseball Game and produces its complete record. It is never driven by the Broadcast.
_Avoid_: engine, backend

**Broadcast**:
The 3D presentation a user watches — field, motion, scorebug, pop-ups, commentary — reading the Sim's record of a Game.
_Avoid_: viewer, renderer (renderer is a part of the Broadcast, not the whole)

**Rulebook**:
The rules a Game is played under, supplied as input data: real baseball, a user's fantasy rules, or anything between. Changing the Rulebook never requires changing the Sim's shape.
_Avoid_: settings, game options

**Attribute**:
One named, editable measure of a Player's ability. The Attribute model is deliberately small enough that a fantasy creator can look at a full Player sheet without being overwhelmed.
_Avoid_: stat, skill, rating (rating reserved for derived/composite values, if any)

**Decision**:
A management choice offered during a Game (lineup, pitching change, steal call, and similar). It is answered by a human or by the Auto-manager, and every answer is recorded in the Game's record.
_Avoid_: input, command

**Game Record**:
The complete, replayable account of a Game — its events, **Decision**s and answers, and ball-flight samples. It is the only channel from the **Sim** to the **Broadcast**.
_Avoid_: replay (a replay is the act of playing back a Game Record), log, save (a save is a stored collection of Game Records plus League state)

**Auto-manager**:
The AI that answers a **Decision** when no human does — by choice, or because a timeout elapsed.
_Avoid_: CPU, bot

**League**:
Any of the optional, customizable layers above the Game — seasons, minors, scouting, finances, front-office personalities. A League consumes the Sim; nothing in a League changes how a single Game is played beyond its **Rulebook**.
_Avoid_: franchise, dynasty (names of specific future League layers, not the concept)
