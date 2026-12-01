# Williams System 7

## Game Status

The byte at 0xC9 holds the game status (except on HyperBall, see
below, and Rat Race, see Memory):

| value | when |
|---|---|
| 0x00 | game in progress |
| 0x01 | attract mode after power-on; on some games also after a game |
| 0x02 | attract mode after a game has ended (not on every game) |
| 0x19 | Cosmic Gunfight only: attract mode after a game has ended |
| 0xFF | Firepower II: during each end-of-ball bonus count; Cosmic Gunfight: at game start and during a restart |

Firepower II (`fpwr2_l2`) writes 0xFF to this byte for 0.2 to 1.2 seconds
at the end of every ball, so reading it as a `bool` gives one false "game
over" per ball on that game.  The 10KB generic map masks the byte with 0x03
and treats 1 and 2 as game over, the same approach as the System 6 maps
(see GitHub issue #171).

Cosmic Gunfight (`csmic_l1`) writes 0xFF for about 0.05 seconds at each
start with its balls in place.  After a restart during a game, it stayed at
0xFF for 13 seconds until the balls were back, which a `bool` reads as an
extra "game over".  It ends games at 0x19, which the mask reads as 1.  In two
of the three games, 0x18 (which the mask reads as 0) appeared for one frame
first.

Measured with headless PinMAME, sampling the byte on every emulated frame
through complete games:

| ROM | map | 0xFF between balls | after a game | `bool` rule | masked rule |
|---|---|---|---|---|---|
| `fpwr2_l2` | generic-10KB | every ball | 2 | one false rise per ball | one rise per game |
| `pharo_l2` | generic-10KB | never | 1 (1, then 2 four seconds later on a cabinet) | one rise per game | same |
| `jngld_l2` | generic-10KB | never | 1 | one rise per game | same |
| `barra_l1` | generic-10KB | never | 1 (2 after the two-player game) | one rise per game | same |
| `bk_l4` | generic-10KB | never | 1 (2 after the two-player game) | one rise per game | same |
| `csmic_l1` | generic-10KB | never (at game start and during a restart) | 0x19 | one rise per game, two with a restart | one rise per game |
| `solar_l2` | generic-10KB | never | 1 | one rise per game | same |
| `tmfnt_l5` | generic-10KB | never | 1 | one rise per game | same |
| `wrlok_l3` | generic-10KB | never | 2 | one rise per game | same |
| `strlt_l1` | generic-12KB | never | 2 | one rise per game | same |
| `lsrcu_l2` | lsrcu_l2 | never | 2 | one rise per game | same |

The masked rule gives the right answer on all eleven.  The 12KB generic map
and `lsrcu_l2` still use `bool`: it was correct on `strlt_l1` and
`lsrcu_l2`, but the 12KB map does not work for HyperBall (below) or Rat Race
(see Memory).

On `jst_l2`, `vrkon_l1`, `thund_p2`, `thund_p3` and `dfndr_l4`, the byte
goes from 1 to 0 when a game starts.  None of these was played to a normal
game end, so their end-of-ball and end-of-game values are untested.

On HyperBall (`hypbl_l6`), 0xC9 is not the game status.  It is 0x21 before
and after a game and never 0 during one, so `game_over` in the 12KB generic
map is always true.  Player 1's score is 4-byte BCD at 0x4C, not 0x38.  0xE7
looks like the status byte (1 before a game, 0 during it, 1 after it), but
its value after a game has only been seen once.

evilwraith confirmed the `fpwr2_l2`, `pharo_l2` and `jngld_l2` rows on a
cabinet (see the pull request for this change).  On Pharaoh, 0x58 counts
down in BCD on the last ball, so "ball in play is 0" is not a substitute
for this byte there.

With the masked rule, a restart (Start pressed during a game) does not raise
`game_over` on any of the eleven.  With `bool`, it does on Cosmic Gunfight.
Star Light can show 1 for about four seconds at the end of a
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
