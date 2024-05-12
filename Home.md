# PERRY

## Description

Perry is a project to build an application/game in c/c++. But the main specificity is for now to build everything dynamically with a bunch of interfaces in static libraries & dynamic libraries.

## Interfaces (+1)

> Done=✅ InProgress=⚠️ NotStarted=❌ (obviously done means only that there is working version but he can evolve)

- graphics3 ✅
  - window ✅
  - graphic ✅
  - event ⚠️
- graphic2 ❌ (major change should make the graphic3 inherit from graphic2, but for now there is only graphic3 with not implemented method on abstraction).
- sound ❌
- physics ❌
- engine ⚠️ (for now it's include by default in the project for dynamic loading purpose)

## Handled Libraries (+3)

- Raylib
- Sfml
- Sdl

## Compilation

- Cmake

Fetching dependencies, Handling static interface, shared abstraction, project, cross platform. cmake is obviously needed.

## Cross platerform 

This project will work on windows, macOS, linux (cross-plateform is a mandatory). but for now I start this project on linux, and now I run/update the project on Mac.
Then all versions until the `BETA` of this project, will only be tested on MacOs.