# Lamplight

<a href="https://lamplight-3f73bcce09.vercel.app"><img src="docs/lamplight.webp" width="838" alt="Lamplight: a lighthouse on a rock throws its beam over a dark, foggy bay, a sailing boat follows the pool of light, and another is already in the harbour"></a>

You turn the lamp of a lighthouse and lead boats through the fog, past the rocks. Eight in the harbour win the night, two on the rocks lose it.

**[Play it in your browser](https://lamplight-3f73bcce09.vercel.app)**

Lamplight is a 3D game made with [ORC BLOOD](https://github.com/TheOrcDev/orc-blood), an open-source game engine for coding agents ([orcblood.dev](https://www.orcblood.dev)). This is its whole source: take it apart, change it, or make another game out of it.

## Keys
| Key | What it does |
|---|---|
| A or left arrow | turn the lamp left |
| D or right arrow | turn it right |
| Space, held | the light goes further out |
| R | a new night, at any time |
| Any of these, or Enter | begin, on the title |
| M | sound on and off |

You need a computer with a keyboard and a current Chrome, Edge or Brave. There is no version for phones yet.

## Run it from the source
You need Linux on x86-64, a Mac with Apple silicon, or Windows 10 or 11 on x86-64, with Node 22 or newer and Git. First the engine's command, `orc`, in the version this game was made with:

```sh
git clone https://github.com/TheOrcDev/orc-blood
cd orc-blood
git checkout -q v0.12.0          # the released version 0.12.0
npm install -g ./cli             # makes the command `orc`; keep this folder
orc doctor --install             # fetches the tools, about 480 MB (Windows: 950 MB)
cd ..
```

Then the game:

```sh
git clone https://github.com/TheOrcDev/lamplight
cd lamplight
orc open                         # play it in your browser, Ctrl+C ends it
orc check                        # checks everything a program can judge, and plays the kept games in plays/
```

If npm may not write there (EACCES), leave its line out and write `node ../orc-blood/cli/orc.mjs` wherever it says `orc` (inside `orc-blood` itself: `node cli/orc.mjs`). The [ORC BLOOD README](https://github.com/TheOrcDev/orc-blood#from-nothing-to-a-game) says more about setting it up.

## Change it with your agent
Start your coding agent in the `lamplight` folder, tell it to read `AGENTS.md` first, and say what should be different, for example:

> Let a storm come up after the fifth boat: higher waves, and gusts that push the boats aside.

The rules of the night are in `game/night.blood`, the shapes in `game/shapes.blood`, the picture in `game/picture.blood` and the words in `game/words.blood`.

## How it was made
Made by an AI agent that began with nothing but the ORC BLOOD landing page. It mended its own game after looking at the pictures, and then made two changes a player might ask for: fog, and a harder night. For that last part the agent was no longer a stranger to the project. No person has changed the code by hand, and only the game's own simple computer player had won it when it went online.

There are no files of models, pictures or sounds: the shapes are formulas in the code, and the engine makes the sounds from numbers.

The copy of the engine in `engine/` is ORC BLOOD 0.12.0, unchanged.

## Licence
Lamplight is under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), as you like. A few parts of the engine are taken from others and keep their own licence: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Who made what is in [CREDITS.md](CREDITS.md).
