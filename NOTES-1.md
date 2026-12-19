> **Replaced by [experimental 2](https://github.com/its-me-ojas/REFramework/releases/tag/crossover-macos-experimental-2)**, which fixes a freeze that could happen while the game was starting (1 of 9 test launches with this version).

**Experimental and unofficial.** A patched [REFramework](https://github.com/praydog/REFramework) for Macs running games through CrossOver with D3DMetal, where the official build crashes or shows no menu.

**Tested only with PRAGMATA** (Steam build 24543093) on a MacBook Air M4 (16 GB), macOS 27.0.1, CrossOver 26.3 (modified copy, D3DMetal 4.0 beta 4). Other games, an unmodified CrossOver, Windows and Linux/Proton are untested.

### Install
1. Close the game and back up your save. If the game folder already has a `dinput8.dll`, back that up too.
2. Copy `dinput8.dll` into the game folder, next to the game's `.exe`.
3. In CrossOver, open **Wine Configuration** for the bottle, go to **Libraries**, add `dinput8` and set it to **Native then Builtin**.
4. Start the game. The menu opens by default. Its key is Insert, which Mac keyboards don't have, so set another one under **Configuration > Menu Key**.

To uninstall, delete `dinput8.dll` from the game folder.

### Source and credits
- Built by GitHub Actions from commit 9f9aa991d03a07c778463d92e7dd43afc8efe0bc ([build log](https://github.com/its-me-ojas/REFramework/actions/runs/50524114387)), based on REFramework nightly 01476.
- REFramework is by praydog and contributors (MIT licence, included).
- The Mac fix is [PR 1847](https://github.com/praydog/REFramework/pull/1847) by Luminaismythorn, adapted from PR 1589 by Seraphim0916, with a safer command queue search written with Claude Code.

`dinput8.dll` SHA-256: `a1f2f5f7899639219fd81bd1a1d1faebda7cecc319fcdc5e6a8fdaeff9649ca7`
