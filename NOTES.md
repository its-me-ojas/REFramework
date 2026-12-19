**Experimental and unofficial.** A patched [REFramework](https://github.com/praydog/REFramework) for Macs running games through CrossOver with D3DMetal, where the official build crashes or shows no menu.

**Tested only with PRAGMATA** (Steam build 24543093) on a MacBook Air M4 (16 GB), macOS 27.0.1, CrossOver 26.3 (modified copy, D3DMetal 4.0 beta 4). Other games, an unmodified CrossOver, Windows and Linux/Proton are untested.

### Changed since experimental 1
- Fixed a freeze that could happen while the game was starting. Experimental 1 froze in 1 of 9 test launches. This build started normally in 20 of 20. Those launches only checked startup, not longer play.

If it still freezes for you, force quit the game, launch it again, and please report it on PR 1847.

### Install
1. Close the game and back up your save. If the game folder already has a `dinput8.dll`, back that up too.
2. Copy `dinput8.dll` into the game folder, next to the game's `.exe`.
3. In CrossOver, open **Wine Configuration** for the bottle, go to **Libraries**, add `dinput8` and set it to **Native then Builtin**.
4. Start the game. The menu opens by default. Its key is Insert, which Mac keyboards don't have, so set another one under **Configuration > Menu Key**.

To uninstall, delete `dinput8.dll` from the game folder.

### Source and credits
- Built by GitHub Actions from commit 0f421a446db2681aa668d5207f124f907233578a ([build log](https://github.com/its-me-ojas/REFramework/actions/runs/50533291676)), based on REFramework nightly 01476.
- REFramework is by praydog and contributors (MIT licence, included).
- The Mac fix is [PR 1847](https://github.com/praydog/REFramework/pull/1847) by Luminaismythorn, adapted from PR 1589 by Seraphim0916, with a safer command queue search written with Claude Code.

`dinput8.dll` SHA-256: `f92af650ab3fe88026dd7e44fed80430dc55463a1c9f7d9c8f8fcfdc26bb0325`
