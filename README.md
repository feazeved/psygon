# Psygon

A deck-building roguelite by João Henrique and Felipe Suassuna. You play a little dragon who is a
psychologist, fighting inside patients' minds. Each patient is one of psychology's main problems.

You only ever get the top card of your deck, and choose one of three things to do with it: play it
on the enemy, hold it for later, or give it to the enemy, which uses it on you straight away. Mana
is a resource to manage: running it down to zero heals you and makes you stronger.

## Status

Design phase. The rules are being written in [docs/design.md](docs/design.md); code starts once
they're settled. The first prototype (Rust + macroquad) is frozen at
[feazeved/psygon-prototype](https://github.com/feazeved/psygon-prototype).

## Stack and layout

C++23, CMake, SDL3 (with SDL3_image, SDL3_ttf, SDL3_mixer). No engine. Desktop first, web demo
through Emscripten, Steam later.

| Folder | What it is |
|---|---|
| `core/` | The rules: a pure library with no graphics, files or sound. `apply(state, action) -> events`. Deterministic and tested. |
| `content/` | Cards, enemies, patients and balance numbers as data files. |
| `app/` | The SDL3 game: input becomes actions, events become animations. |
| `sim/` | Command-line tool that plays thousands of fights for balancing. |
| `docs/` | Design and architecture. |
| `art/` | Art. `art/prototype/` holds what came from the first prototype. |

## Who does what

- **João Henrique**: idea, story, art, game rules and overall direction.
- **Felipe Suassuna**: code, architecture.
