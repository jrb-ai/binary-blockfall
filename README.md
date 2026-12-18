# binary-blockfall

BlockFall is a falling-block game for macOS on Apple Silicon, written as raw machine code. No compiler, assembler or linker was used. The program is **2,773 bytes**, and each one is written out in `blockfall.bits` as 8 binary digits with a comment.

It is the third game of a series, after [binary-snake](https://github.com/jrb-ai/binary-snake) and [binary-pong](https://github.com/jrb-ai/binary-pong). As in pong, there was no hex stage. Every byte was typed directly as binary digits.

## Byte count

| Part | Bytes |
|---|---:|
| Mach-O header and 9 load commands | 568 |
| ARM64 code (342 instructions) | 1,368 |
| Data: 38 screen cells of 16 bytes (the emoji with their colour codes, and the top line) | 608 |
| Data: the shapes of the pieces, and which emoji each kind of piece is | 144 |
| Data: wall glyph, key table, terminal escape codes, the two end lines and 11 padding bytes | 77 |
| Empty string table in `__LINKEDIT` | 8 |
| **Total written by hand** | **2,773** |

That is 22,184 binary digits: 7,458 ones and 14,726 zeros.

The file on disk is larger. The two `@` lines in `blockfall.bits` pad with zero bytes: the first up to the code at file offset 1024, and the second so that `__LINKEDIT` starts on the next 16 KiB page. That gives 16,392 bytes. Then `codesign` adds an ad-hoc signature of 344 bytes, so `blockfall` is 16,736 bytes. macOS on Apple Silicon does not run an unsigned executable.

## The game

A piece of 4 blocks falls into a well of 12 columns by 20 rows, between walls of bricks 🧱. There are 7 shapes, and each has 4 turns. Ghosts 👻 show where the piece will land, and a panel shows the next piece.

Every block is an emoji, and it stays that emoji after it lands. A full row explodes 💥, and the rows over it move down. A piece that fills 2 rows or more sets them off one after the other: 💥, then 🔥, then 🎆.

Each 4 rows change the world:

| World | The 7 things a block can be |
|---|---|
| The orchard | 🌱 🍏 🍋 🍊 🍎 🍇 🫐 |
| The animals | 🥚 🐸 🐥 🦊 🦀 🦄 🐳 |
| Space | 🌠 👽 🌟 🪐 🚀 🔮 🌎 |
| The party | 🎁 🍀 👑 🎃 🎈 💜 💎 |

Each 2 rows add speed. A piece falls one row in about half a second at the start, and in about a tenth of a second near the end.

The score is 5 binary digits. You win at 32 rows, when the digits roll over to 100000. A stack that reaches the top is a `STACK OVERFLOW. 💀`.

The emoji are UTF-8 bytes, also written by hand as binary digits. The symbols and the shapes are data: to change one, change its line in `blockfall.bits`. No instruction changes.

## How it works

The screen shows emoji, but the machine works on bits. A row of the well is 16 bits, and a piece is the 4 rows of its box in one 64-bit register. One 64-bit load takes the 4 rows of the well that the box covers. So a collision is one AND, and a landing is one OR.

What each block is takes 3 more bits, in 3 colour planes with the layout of the well. The pieces come from a xorshift random number generator of 3 instructions. The banner of `blockfall.bits` has the registers, the stack frame and the layout of a frame.

## How it was made

Claude Fable 5.2, an AI model by Anthropic, wrote the bytes from prompts by JRB AI. It typed every binary digit itself. It did not call an assembler, and no script produced or converted any digits. Tools only read and checked the work, with one exception: before the code was typed again, a script deleted the old lines. That script wrote no digit.

The design changed after each look and each game by JRB AI: the shapes, the size of the well, emoji that stay when a piece lands, side walls, the top of the well and the win. So the code was typed out in full 3 times (292, 316 and then 361 instructions). Later changes were typed over in place, which left spare words, and most of the code was typed a fourth time to close them up: 342 instructions. Each full build and each change had 0 wrong instruction words at its first build.

Two checks ran on each build. The first compared the comment on every instruction with the disassembler `otool -tv`. The second ran the real program in a pseudo-terminal and compared every frame, byte for byte, with a Python model of the game. Simulated games on that model tuned the speed. These checks are development tools and are not in this repository.

`build.py` is a bit loader, not an assembler. It knows no instructions or labels. It turns each group of 8 binary digits into one byte, applies the `@` padding (its offset is in binary digits too) and signs the file.

## Run

Needs macOS on Apple Silicon, and a terminal of at least 36 columns by 23 rows that shows emoji.

```
python3 build.py
./blockfall
```

Slide with a and d or the left and right arrow keys. Turn with w or the up arrow key. Press s or the down arrow key to move down one row, and space to drop. Press q to quit.

The build is deterministic: `build.py` gives the same 16,736 bytes each time.

## Licence

Apache-2.0. See `LICENSE`.
