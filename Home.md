# PERRY
> YY/MM/DD - vX.X - Author _XXX_ _XXX_
>
> 24/05/29 - v1.0 - Author Perry Chouteau

## Description

Perry is a project to build an application/game in c/c++. But the main specificity is for now to build everything dynamically with a bunch of interfaces in static libraries & dynamic libraries.

# Project

`Done=✅ InProgress=⚠️ NotStarted=❌ (obviously done means only that there is working version but it can evolve)`

## Interfaces (+2)

- [igraphic](IGraphic.md) ✅ (can be declined in graphic2 and graphic3 in the futur. for now library that don't support 3D will just do nothing)
  - window ✅
  - graphic ✅
  - event ✅
- [iaudio](IAudio.md) ❌
  - sound
  - music
- iphysic ❌
- [icore](ICore.md) ✅
- iengine (for now there is no interface, only library derived from interface core)
- inetwork ❌

## [Abstractions](Abstractions.md) (+3)

- graphic
- sound 
- physic ⚠️
- core ✅
- engine ⚠️
- physics
- networks

## [Extra Libraries](Libraries.md)

- DynamicLoad ✅
- ArgsParser ⚠️
- Ecs ❌
- Physics ?

## [Compilation](Compilation.md)

- Cmake ✅

Fetching dependencies, Handling static interface, shared abstraction, project, cross platform. cmake is perfect for all of that.

## Cross platerform

This project will work on windows, macOS, linux (cross-plateform is a mandatory). but for now I start this project on linux, and now I run/update the project on Mac.
Then all versions until the `BETA` of this project, will only be tested on MacOs.

# [Test](Test.md)

- UnitTest ❌
- FonctionalTest ❌

- Compilation ✅
- Core (test core logic) ✅
- Bind (test keyBinding logic) ✅

## [Licence](Licence.md)