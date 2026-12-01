# Williams System 7

## Game Status

The byte at 0xC9 holds the game status (except on Rat Race, see Memory):

| value | when |
|---|---|
| 0x00 | game in progress |
| 0x01 | attract mode after power-on; on some games also after a game |
| 0x02 | attract mode after a game has ended (not on every game) |
| 0xFF | Firepower II only: during each end-of-ball bonus count |

Firepower II (`fpwr2_l2`) writes 0xFF to this byte for 0.2 to 1.2 seconds
at the end of every ball, so reading it as a `bool` gives one false "game
over" per ball on that game.  The 10KB generic map masks the byte with 0x03
and treats 1 and 2 as game over, the same approach as the System 6 maps
(see GitHub issue #171).

Measured with headless PinMAME, sampling the byte on every emulated frame
through complete games:

| ROM | map | 0xFF between balls | after a game | `bool` rule | masked rule |
|---|---|---|---|---|---|
| `fpwr2_l2` | generic-10KB | every ball | 2 | one false rise per ball | one rise per game |
| `pharo_l2` | generic-10KB | never | 1 (1, then 2 four seconds later on a cabinet) | one rise per game | same |
| `jngld_l2` | generic-10KB | never | 1 | one rise per game | same |
| `strlt_l1` | generic-12KB | never | 2 | one rise per game | same |
| `lsrcu_l2` | lsrcu_l2 | never | 2 | one rise per game | same |

The masked rule gives the right answer on all five.  The 12KB generic map
and `lsrcu_l2` still use `bool`: it was correct on `strlt_l1` and
`lsrcu_l2`, but the 12KB map does not work for Rat Race (see Memory).  The
other ROMs of both generic maps were not measured.

evilwraith confirmed the `fpwr2_l2`, `pharo_l2` and `jngld_l2` rows on a
cabinet (see the pull request for this change).  On Pharaoh, 0x58 counts
down in BCD on the last ball, so "ball in play is 0" is not a substitute
for this byte there.

A restart (Start pressed during a game) does not raise `game_over` on any
of the five.  Star Light can show 1 for about four seconds at the end of a
game before settling on 2.

## Memory

System 7 games have 1KB of working memory (RAM) from 0x1000 to 0x13FF.  The
ROM/CPU can access the first 256 bytes of that memory via the "zero page",
using 8-bit addresses of 0x00 to 0xFF.  NVRAM is 4-bit memory from 0x100 to
0x1FF.

Rat Race (`ratrc_l1`) is an exception.  In PinMAME it has RAM from 0x0000 to
0x06FF with no bank, and 8-bit NVRAM from 0x0700 to 0x07FF.  Its game status
is at 0xC8 (1 after power-on, 0 during a game, 2 after a game), and its
credits are one BCD byte at 0x0738.  0xC9 is 0xFF while the ball timer runs
and stays 0xFF after the game ends, so `game_over` in the 12KB generic map
is wrong for this game.
