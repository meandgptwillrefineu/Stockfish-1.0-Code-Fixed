# Stockfish 1.0 JA (Code-Fixed & Cerebellum3Merge Support)

A targeted compatibility and bug-fixed build of **Stockfish 1.0 JA**, updated for modern C++11 compilers and pre-configured to use the **Cerebellum3Merge.bin** opening book [0.1.2].

## Key Fixes & Improvements
* **MovePicker Bounds-Safety Fix:** Fixed an out-of-bounds read (`PhaseTable[-1]`) during main-search initialization [0.1.2]. `pick_move_from_list()` now safely returns `MOVE_NONE` when `phaseIndex` is set to `-1` before advancing to `PH_TT_MOVE` [0.1.2].
* **Search & Evaluation Preserved:** Phase order, move scores, search logic, and evaluation remain 100% faithful to the original Stockfish 1.0 JA [0.1.2].
* **Modern Compiler Compatibility:** Patched to compile cleanly on modern toolchains (GCC, Clang, MinGW-w64) targeting generic `x86-64` without requiring AVX2 or AVX-VNNI [0.1.2].

---

## How to Use (Opening Book Setup)
1. Download the pre-compiled **`stockfish_1.0_ja_x64.exe`** from the [Releases](../../releases) tab [0.1.2].
2. Place your external **`Cerebellum3Merge.bin`** opening book file inside the **same folder** as the `.exe` (the engine's working directory) [0.1.2].
   * *Note: `Cerebellum3Merge.bin` is not embedded in the executable [0.1.2]. By default, the UCI `Book File` option is already set to `Cerebellum3Merge.bin`, or you can point it to a custom path in your Chess GUI [0.1.2].*
3. Load the executable into your preferred UCI Chess GUI (Arena, CuteChess, BanksiaGUI, Fritz, etc.).

---

## Building from Source (Windows)
To compile on Windows using an **x86_64 MinGW-w64 GCC** installation (POSIX thread model), open Command Prompt inside the `src` folder and run [0.1.2]:

```bash
g++ -std=c++11 -O3 -DNDEBUG -Wall -Wextra -m64 -march=x86-64 -mtune=generic -fno-exceptions -fno-rtti -fomit-frame-pointer -fno-strict-aliasing -pthread bitboard.cpp color.cpp pawns.cpp material.cpp endgame.cpp evaluate.cpp main.cpp misc.cpp move.cpp movegen.cpp history.cpp movepick.cpp search.cpp piece.cpp position.cpp square.cpp direction.cpp tt.cpp value.cpp uci.cpp ucioption.cpp mersenne.cpp book.cpp bitbase.cpp san.cpp benchmark.cpp -static -pthread -lm -o stockfish_1.0_ja_x64.exe
