REFramework for CrossOver on Mac (D3DMetal) - experimental 2, unofficial

Tested only with PRAGMATA (Steam build 24543093) on a MacBook Air M4, macOS 27.0.1,
CrossOver 26.3 (modified copy, D3DMetal 4.0 beta 4).

Install
1. Close the game. If the game folder already has a dinput8.dll, back it up.
2. Copy dinput8.dll into the game folder, next to the game's .exe.
3. In CrossOver, open Wine Configuration for the bottle, go to Libraries, add
   dinput8 and set it to "Native then Builtin".
4. Start the game. The menu opens by default; its key is Insert. Mac keyboards
   have no Insert key, so set another one under Configuration > Menu Key.

Uninstall: delete dinput8.dll from the game folder.

Source: https://github.com/its-me-ojas/REFramework/tree/crossover-d3dmetal (commit 0f421a44)
REFramework is by praydog and contributors: https://github.com/praydog/REFramework
Mac fix: PR 1847 by Luminaismythorn, adapted from PR 1589 by Seraphim0916.
The REFramework licence is included in this archive.
