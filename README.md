<div align="center">

# Make it realistic

**Turn a simple three.js browser game into a realistic one with a single prompt in Claude.**

[Quick start](#-quick-start) · [Your own game](#-use-it-on-your-own-game) · [How it works](#-how-it-works) · [Requirements](#-requirements) · [Troubleshooting](#-troubleshooting)

</div>

---

Upload one text file next to your game and type `Make it realistic`. The file gives Claude 100 graphics upgrades to choose from, a ready-made graphics kit, and a method for picking, building and checking them. Claude normally uses about 25 to 35 of the 100, chosen to suit your game.

## 🚀 Quick start

No game yet? Start with this one.

**1. Make a simple game.** Send this prompt and save the generated `index.html`:

```text
Make me a simple 3D racing game that runs in the browser: one index.html file with three.js, a car on a road by the sea, arrow keys to steer, and a finish line.
```

**2. Make it realistic.** Attach [`make-it-realistic.txt`](make-it-realistic.txt) and send:

```text
Make it realistic
```

If you start a new chat for step 2, attach `index.html` as well.

## 🎮 Use it on your own game

Skip the first prompt. Attach your game together with `make-it-realistic.txt`, or put the file in the game's folder if you use Claude Code, and send `Make it realistic`.

Keep a backup or commit your game first.

## 🔍 How it works

The file tells Claude to:

1. Extract the graphics kit and take pictures of the untouched game.
2. Decide what the place should look like, then choose the upgrades that affect most of the screen.
3. Build a first version, then look at it and fix it for at least five rounds.
4. Play the game through to check that the rules, controls and goal are unchanged.

You should get `<game>-realistic.html`, a single file next to your original, and a short summary of what changed. Results vary from run to run.

The upgrades cover light, sky, ground, materials, water, objects, people, effects, camera and sound.

## 📦 Requirements

| | |
| --- | --- |
| **Game** | A browser game made with three.js. The kit needs three.js r182 or newer; Claude is told to update older games. |
| **Best with** | Claude Code or another setup where Claude can run commands, use Node.js 18 or newer, and open a browser to check its work. |
| **Internet** | Needed while building, to download textures, skies and models. |

Plain chat can work too, but with limits: Claude may be unable to test the game, and textures may load from the internet each time you play.

Canvas 2D, Unity, Godot, Unreal and Roblox are untested. The kit does not run there, although the upgrade descriptions can still serve as guidance.

## 🛠 Troubleshooting

| Problem | Try this |
| --- | --- |
| Blank page when you double-click the game | Ask Claude to build the single-file version with `kit/one.mjs`. For a multi-file version, run `python3 -m http.server` in the game folder and open `http://localhost:8000`. |
| Surfaces have no texture | Check your internet connection, or ask Claude to pack the textures into the game with `kit/get.mjs`. |
| The game runs slowly | Ask Claude to apply upgrade 90, which lowers quality automatically on slow machines. |
| Claude stopped early or skipped steps | Ask it to read the file to the line `END OF FILE` and continue with THE METHOD. |
| It still looks fake | Tell Claude which one thing gives it away and ask for another round. |

## 📁 Files

| File | Purpose |
| --- | --- |
| `README.md` | This guide |
| `make-it-realistic.txt` | The method, the 100 upgrades and the graphics kit, to attach to your prompt |

## 📄 Licence and credits

The text and code in `make-it-realistic.txt` are free to use and change in your own games, including commercial ones.

Outside material keeps its own licence:

- [Poly Haven](https://polyhaven.com) and [ambientCG](https://ambientcg.com): textures, skies and models, CC0
- [three.js](https://threejs.org): MIT
- [meshoptimizer](https://github.com/zeux/meshoptimizer): MIT
