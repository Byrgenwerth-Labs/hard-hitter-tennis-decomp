<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg">
  <img src="docs/readme/banner-light.svg" alt="Hard Hitter Tennis. USA. Nothing was tidied before it shipped. With the share of its functions and code matched so far." width="100%">
</picture>

<div align="center">

*A byte-matching decompilation of Hard Hitter Tennis (USA)*<br>
*(PlayStation 2): C that the original compiler turns back*<br>
*into the game's own instructions, function by function.*

</div>

<div align="center">

<sub>[status](docs/status.svg) &nbsp;·&nbsp; [open questions](docs/open-questions.md) &nbsp;·&nbsp; [which C gives which code](docs/idioms.md) &nbsp;·&nbsp; [the source rules](AGENTS.md)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-how-it-works-dark.svg">
  <img src="docs/readme/heading-how-it-works-light.svg" alt="How it works" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/how-it-works-dark.svg">
  <img src="docs/readme/how-it-works-light.svg" alt="The source in src/ is compiled again with the original compiler and options, and compared with the original, function by function." width="100%">
</picture>

A byte-matching decompilation of **Hard Hitter Tennis (USA)**, PlayStation 2, SLUS-20568.
The disc shipped unoptimised and with its debug info, so types, names and source files are the originals.

**Progress:** all 1,897 functions match and pass the source rules (1,229,076 bytes). 26 of them need a test, or code that is switched
off, of which only an older release shows more than its size. 16 have an empty arm or switched-off code that changes no byte and is taken from that release, because
this one has signs of it. One has a block of assembly. AGENTS.md has the rules for all three.
`python tools/compare.py` and `build/bin/rules` print the current figures.

<a id="setup"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-setup-dark.svg">
  <img src="docs/readme/heading-setup-light.svg" alt="Setup" width="100%">
</picture>

1. Put your disc's `SLUS_205.68` in `orig/`. SHA-1: `391d7c00fe865ca9fadaec5ea30d19c1230448e9`
2. Get `ee-gcc2.96`, `ee-gcc2.9-991111` and `ee-gcc2.9-991111-01` from [decompme/compilers](https://github.com/decompme/compilers), each in a folder of its name
   under `~/ps2-compilers`. For another place, change `config/toolchain.json` or set `HH_COMPILERS`.
   They are Linux programs. On Windows the scripts run them through WSL.
3. Run `python tools/extract.py`, then `python tools/compare.py`.

4. Build the C tools with the host `gcc` in WSL: `wsl.exe -e make -C tools`. They go to `build/bin/`.

You need Python 3.9 or later. `pip install capstone` adds instruction text to the listings.

<a id="working-on-a-function"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-working-dark.svg">
  <img src="docs/readme/heading-working-light.svg" alt="Working on a function" width="100%">
</picture>

```
python tools/compare.py --todo 20               # the smallest functions still to do
python tools/show.py game_AnmDummy              # prototype, locals, original source lines and instructions with names
python tools/show.py game/game_anm.c            # a file's variables and functions, in order
python tools/compare.py                         # the gate: build what changed and compare everything
```

The C tools run in WSL. From PowerShell, put `wsl.exe -e` in front:

```
build/bin/draft game_AnmDummy                   # a first draft in C; also FILE.c, or all -o build/draft/src
build/bin/match game_AnmDummy                   # compile, compare, and show what differs by statement (-a: every instruction)
build/bin/match game/game_anm.c                 # one line for each function in the file
build/bin/match -l                              # the functions in src/ that the original wrote in another form
build/bin/near ai_AlgBsCrossRally               # near-twins, what to replace, and the version in each sibling release
build/bin/near all 20                           # the families of similar functions that save the most work
build/bin/rules                                 # check src/ against the source rules (exit code 1: a [match] rule is broken)
build/bin/older game_CheckGood                  # what the release of December 2001 has on lines that left no code here (-a: every line)
build/bin/older game/game_anm.c                 # one line for each function in the file; also "all"
build/bin/older check                           # does 2001 have the tests that config/older-tests.csv lists?
build/bin/as2001 all                            # compile src/ with the older compiler and compare with 2001: shows wrong structures
build/bin/as2001 game_CheckGood                 # where the two differ; also FILE.c; -s DIR for another source folder
```

- Below a MATCH, `structure:` means that the bytes are right but the original was written in another form, and says which one
  probably. Settle these before a function is finished. There is nothing to do about the other two: `prototype:` is a call that had
  no prototype in the original (use the header's), and `layout:` counts statements that only share a line. `match -ll` lists the
  `prototype:` notes too.
- For a whole file, `match` also has lines about its variables. `VALUE`: only one of the two versions gives it an initial value,
  and `= 0` counts as one. `ORDER`: the original defines it in another place. Correct both; no verdict depends on them, and
  `compare.py` doesn't show them.
- `match` gives the same verdicts as `compare.py`.
- `CONSTANTS` lines, only from `compare.py`, are about the constants of a file as a whole: a text is missing, too much, or in another place. They
  count for the exit code. Code that can't be reached leaves no instructions, so only its texts show whether it is there.
- In a draft, `??` marks something it doesn't express, or a constant that the compiler folded from others.
  `bash tools/draft_measure.sh` (from Git Bash) drafts, compiles and compares everything. The drafts of what src/ doesn't have yet are
  then in `build/draft/todo/src`. It overwrites `build/draft/src`, so copy a draft
  before editing it.
- To use another source folder: `match -s DIR`; `HH_SRC` for `near` and `rules`; `HH_SRC` and `HH_BUILD` for `compare.py`.
  From PowerShell, `$env:WSLENV = 'HH_SRC'` passes the variable on to WSL. `tools/near.conf` says where the siblings are: in `orig/`, too.
- `DECLARE` lines are about a file's variables. Fix them too; they don't change the verdict.
- Write Japanese strings in UTF-8.

Write it in the file it came from, under `src/`, in address order. Types, prototypes and globals are already in
`include/`. File-scope `static` variables are not: copy them from `show.py FILE.c`.

A function counts as matched when its length and every instruction are identical, every address points at the same
function, variable or constant as in the original, and it declares the same static variables, unused ones included. It
must also pass the [match] rules (`rules`); until then it is MATCH-PENDING.

<table>
<tr>
<td>
<details>
<summary><b>The progress map</b></summary>

<img src="docs/status.svg" alt="Progress map" width="780">

<sub>Left: every function in address order; green is matched, yellow-green is open. Right: every source file, sized by its functions, filled from the bottom with its matched share. `python tools/status_chart.py` redraws it from `config/functions.csv` and `notes/open/`. `python tools/progress_report.py FILE` writes an objdiff report for [ByteMatch](https://bytematch.dev); it counts every function, the libraries included.</sub>

<!-- status:figures -->1,897 of 1,897 functions matched (100%), 1,229,076 of 1,229,076 bytes (100%).

<!-- whole:figures -->With the libraries that the program contains: 3,787 of 4,449 functions (85.12%), 1,572,840 of 1,938,080 bytes (81.15%). [ByteMatch](https://bytematch.dev/Byrgenwerth-Labs/hard-hitter-tennis-decomp) shows these.

<!-- linked:figures -->Linked: 84 of 91 files, 1,091,228 of 1,229,076 bytes (88.78%), come out of the linker as they are in the original, with their constants and variables. [`config/linked.csv`](config/linked.csv) says why the others don't yet: a function is open, or variables stand in another order. `python tools/link.py --write` repeats it, after `tools/compare.py`. What this project doesn't have is known to the linker only by its address.

</details>
<details>
<summary><b>What is missing</b></summary>

The map and the first line of figures count the code of `src/`: 1,229,076 of the 1,975,556 bytes of code in the executable (62%). The rest isn't here:

| What | Functions | Bytes | |
|---|---|---|---|
| Libraries that come with the tools: Sony's, the C library, GCC's | 160 | 56,748 | part of every PS2 game |
| RenderWare, with the libpng and zlib in it | 84 | 18,720 | Criterion's library |
| Without a name: the space between functions, and small pieces of the libraries |  | 2,008 |  |

The programs for the vector units, 32,432 bytes, are here: 10 files in [`vu/`](vu), in the language of Sony's assembler. `python tools/vu.py check orig/SLUS_205.68 vu` compares them with the original, and all are identical. The figures don't count them.

More of the program's code is in [`named/`](named), compared by the functions' names alone, because it has no debug info or isn't the studio's: those parts of Sony's libraries, of the C library (newlib) and of GCC's own functions that are solved in one of these projects and have exactly the same instructions here (`named/shared/`). Of its 2,308 functions 1,890 match (343,764 bytes), with everything they refer to; 418 still differ. `python tools/named.py` compiles and compares them, and [`config/named.csv`](config/named.csv) lists each with its state. These are first versions; the names of types, members, parameters and of some files are ours. The map doesn't count them; the figures with the libraries do. newlib and GCC's library are other people's work under their own licences: `named/shared/newlib/COPYING.NEWLIB`, `named/shared/newlib/COPYING.GCC` and the heads of the files.

[`config/left_out.csv`](config/left_out.csv) names every function of it.

**Before any code is left out of this project, for whatever reason, the project's owner has to be asked.** That goes for people and for AI agents alike.

</details>
<details>
<summary><b>Compiler</b></summary>

| | |
|---|---|
| Compiler | Sony EE GCC 2.96 (`2.96-ee-001003-1`), C |
| Assembler | the one from `2.9-ee-991111` |
| Compiler flags | `-O0 -g -G8 -fno-common`; the last changes no instructions, only where globals without a value stand |
| Assembler flags | `-g -G8` |
| Float constants | rounded to nearest by a workaround: `"floats"` in `config/toolchain.json` |
| Short loops | padded to 9 instructions by a workaround: `"loops"` |
| Source encoding | UTF-8 here, converted to Shift-JIS for the compiler: `"encoding"` |

- `-g` changes the code: it stops the assembler from filling branch delay slots.
- The assembler from 2.96 leaves out a `nop` after floating-point compares, so `ai_NoTimePowerControl` fails with it.
- An unused local still takes stack space. If only the frame size differs, look at the locals in `show.py`.

**The two workarounds.** Both stand in for a 2.96 release that isn't available. Each build makes a temporary copy of the
compiler and changes it. The compiler folder is not touched, and removing a setting turns its workaround off.

*Floats.* Our 2.96 cuts decimal constants off: `0.1f` becomes `0x3DCCCCCC`, where the original has
`0x3DCCCCCD`. About 1,800 constants in the game are affected. Ten places choose the rounding. What it rests on:

- With the unchanged 2.96, 13 of 14 test functions match, and the other one differs only in float constants. With the
  workaround, all 14 match. None of the compiler options tried changes the rounding.
- Over 1,870 machine-made drafts, 1,431 match with the workaround and 1,187 without it. None matches only without it.
- 2.9-ee-991111 (three builds) and SN's 2.95.2 (v2.73a) round to nearest, but generate different code.
- European Tennis Pro has cut-off constants, as the unchanged 2.96 gives. Hard Hitter 2 (Europe) has rounded ones.

*Short loops.* To avoid a processor fault, the compiler fills very short loops without a call with nops. The original makes
them 9 instructions long, and our 2.96 makes them 7. The length is one constant, in four places. What it rests on:

- The original's 1,897 functions have 33 such padded loops, and all of them are 9 long, whatever was in the loop.
- Over all drafts, 23 more functions match with it and none is lost. With 8, 10, 11 or 12, none is gained.
- European Tennis Pro has loops of 7, and Hard Hitter 2 (Europe) has 9: the same split as for the floats.
- Not proven: up to which length the original pads. No function here depends on it.

So the original was probably built with another 2.96 release, but that isn't proven.

Long functions (2,296 bytes), `switch` statements and string constants, Japanese ones included, have been shown to match.

</details>
<details>
<summary><b>Layout</b></summary>

| Path | |
|---|---|
| `src/` | the decompiled C, in the original's folders. `movie/movie_in.h` and `movie/defs.h` are the original's own headers, named in the debug info |
| `include/types.h`, `functions.h`, `globals.h` | generated from the debug info; don't edit |
| `include/library.h` | the library functions the game calls. Written by hand from their public interfaces, so correct it when a call shows it wrong |
| `include/common.h` | what each source file includes |
| `config/functions.csv`, `variables.csv`, `symbols.csv` | generated: every function, variable and symbol, with addresses |
| `config/older-tests.csv` | written by hand: the accepted places where only the release of 2001 shows a test or code that can't be reached (AGENTS.md, R17) |
| `tools/extract.py` | regenerates all of the above. `build.py --types` checks every struct's size and offsets |
| `docs/idioms.md` | which C gives which instructions with this compiler |
| `docs/numbers.md` | what the game's numbers mean: phases, modes, cameras, sound effects, court lengths |
| `docs/open-questions.md` | what finished functions still leave unexplained |
| `tools/test/`, `tools/tests/rules/` | test data for the comparison and the rule checker; not project source |
| `AGENTS.md` | the source rules for this project |

After changing a comparison tool, run `build/bin/plant`: both programs must accept every right answer in `tools/test/` and
report every planted mistake. `build/bin/mutate` plants a mistake in every matching function of `src/`. After changing the
rule checker, run `build/bin/rules --test`. `older check` needs the release of 2001, which `tools/near-older.conf` names.

</details>
<details>
<summary><b>Not done yet</b></summary>

- There is no link step: functions are compared one by one, and no complete executable is built.
- RenderWare, Sony's libraries and the C library are optimised and are not part of the 1,897 functions.

</details>
<details>
<summary><b>Related releases</b></summary>

| Release | Repository |
|---|---|
| Hard Hitter Tennis, USA (SLUS-20568) | this one |
| Hard Hitter, Japan (SLPS-20098) | [hard-hitter-japan-decomp](https://github.com/Byrgenwerth-Labs/hard-hitter-japan-decomp) |
| Hard Hitter 2, Japan (SLPS-20173) | [hard-hitter-2-japan-decomp](https://github.com/Byrgenwerth-Labs/hard-hitter-2-japan-decomp) |
| Centre Court - Hard Hitter, Europe (SLES-50636) | [centre-court-hard-hitter-decomp](https://github.com/Byrgenwerth-Labs/centre-court-hard-hitter-decomp) |
| Hard Hitter 2, Europe (SLES-51057) | [hard-hitter-2-europe-decomp](https://github.com/Byrgenwerth-Labs/hard-hitter-2-europe-decomp) |
| European Tennis Pro, Europe (SLES-51813) | [european-tennis-pro-decomp](https://github.com/Byrgenwerth-Labs/european-tennis-pro-decomp) |

Hard Hitter 2 (Europe) has the same functions, nearly all at the same size. European Tennis Pro shares most of them. The other three
use an older compiler, which keeps tests that this one removes: docs/older-releases.md says what they show.

</details>
<details>
<summary><b>Licence</b></summary>

The project's own work is dedicated to the public domain under [CC0 1.0](LICENSE). That isn't every file: [LICENSE](LICENSE) names what it doesn't cover, among it code and libraries by others, which keep their own licences (some the GNU General Public License), the pictures of this page, and the game itself.

</details>
<details>
<summary><b>Disclaimer</b></summary>

No executable, picture, sound or other file from a disc is in this repository, and neither is a compiler. You need your own copy of the
game. This is an unofficial project, not connected with the game's developer or publishers.

Rights holders who have a concern about this repository can write to the e-mail address on
[the organization's GitHub profile](https://github.com/Byrgenwerth-Labs).

</details>
</td>
</tr>
</table>
