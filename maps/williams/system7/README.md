# Williams System 7

## Game Status

The byte at 0xC9 holds the game status (except on HyperBall, see
below, and Rat Race, see Memory):

| value | when |
|---|---|
| 0x00 | game in progress |
| 0x01 | attract mode after power-on; on some games also after a game; Joust: while the end-of-game bonus is added |
| 0x02 | attract mode after a game has ended (not on every game) |
| 0x09, 0x49 | Varkon only: attract mode after a game has ended (0x49 in games that used the ramp chamber) |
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

Varkon (`vrkon_l1`) ends games at 0x09 or 0x49, which the mask also reads as
1.  In four of its six games, 0x08 or 0x48 (which the mask reads as 0)
appeared for one frame first.

On Joust (`jst_l2`), the byte changes to 1 when the game ends, but the
end-of-game bonus is added over the next 8 seconds or so.  The byte changes
to 2 after the last score change, 8 to 10 seconds after it changed to 1.  A
score saved when `game_over` first becomes true is too low, with either
rule: in one game, player 1 went from 516,870 to 567,870 with no more switch
hits.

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
| `jst_l2` | generic-10KB | never | 1, then 2 after 8 to 10 seconds | one rise per game | same |
| `vrkon_l1` | generic-10KB | never | 0x09 or 0x49 | one rise per game | same |
| `strlt_l1` | generic-12KB | never | 2 | one rise per game | same |
| `dfndr_l4` | generic-12KB | never | 2 (1 for one frame first in three of six games) | one rise per game | same |
| `thund_p2` | generic-12KB | never | 1 | one rise per game | same |
| `thund_p3` | generic-12KB | never | 1 | one rise per game | same |
| `lsrcu_l2` | lsrcu_l2 | never | 2 | one rise per game | same |

The masked rule gives the right answer on all sixteen.  The 12KB generic map
and `lsrcu_l2` still use `bool`: it was correct on `strlt_l1`, `dfndr_l4`,
`thund_p2`, `thund_p3` and `lsrcu_l2`, but the 12KB map does not work for
HyperBall (below) or Rat Race (see Memory).

On Thunderball (`thund_p2` and `thund_p3`), 0x58 is not the current ball.  It
stays at 1 while all of a player's starting balls are played, and appears to
be the wave number.

HyperBall (`hypbl_l6`) has its game state at different addresses, so the
12KB map's `game_over`, `scores` and player addresses do not work for it.
Its game status is at 0xE7: 1 after power-on, 0 during a game, and 1 after a
game.  After a game with a new high score, it is 2 during initials entry and
then 3.  A `bool` was correct in all six games tested, but the 0x03 mask
would read 3 as false.  Player 1's score is 4-byte BCD at 0x4C and player
2's is at 0x50.  These addresses match Jess Askey's disassembly of HyperBall
L-4 (https://github.com/jessaskey/wms_perc).

evilwraith confirmed the `fpwr2_l2`, `pharo_l2` and `jngld_l2` rows on a
cabinet (see the pull request for this change).  On Pharaoh, 0x58 counts
down in BCD on the last ball, so "ball in play is 0" is not a substitute
for this byte there.

With the masked rule, a restart (Start pressed during a game) does not raise
`game_over` on any of the twelve ROMs where a restart was tested.  With
`bool`, it does on Cosmic Gunfight.  It was not tested on Joust and Varkon,
where Start had no effect during a game, or on the two Thunderball ROMs,
where it added a second player.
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
and stays 0xFF after the game ends, so the 12KB generic map's `game_over`
address does not work for this game.
