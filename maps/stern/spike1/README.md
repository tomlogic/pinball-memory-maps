# Stern SPIKE 1 Memory Mapping

## Introduction

A SPIKE 1 game (2015–2020: Legends of Wrestlemania through Heavy Metal) is a Linux
program on an ARM CPU board, a static ELF that still carries its symbol table. There
is no ROM image and no NVRAM chip to map: PinMAME runs the program in a memory of its
own, and a map's addresses are addresses in that running program (the platform file's
*Program data* region). Settings, audits and high scores are loaded into it from the
game's save files at boot and written back as they change.

Because the symbols are there, nothing in these maps was found by pattern or by
watching memory. Every address is the value of a symbol or an entry of one of the
program's own tables, read by a generator from the `game` file of Stern's update for
that revision. Two programs of one title never share addresses (Primus 1.03 and 1.04
differ in every field), so each revision has its own map.

Each map's `_notes` say what it was checked against. Ghostbusters LE and Game of Thrones
LE were read on a running game; KISS LE, Whoa Nellie, Primus 1.03 and Can Crusher 1.01
were checked by buffdriver against saved files and live memory of played games (pull
request #212); the other four are from the program only.

Transformers The Pin (1.0.18) is built on an older framework and has none of the
tables below; these rules do not apply to it.

## Records

Settings, audits and high scores are three arrays of checked records. In memory all
three run **downwards**: record ID 1 has the highest address and ID *n* the lowest.

```
adjustment, 8 bytes         +0  32-bit little-endian value
                            +4  check byte: 0xFF minus the 8-bit sum of the four value bytes

audit, 16 bytes             +0  total (what the service menu shows)
                            +4  in-game count
                            +8  recent (cleared by "reset recent audits")
                            +12 check word: 0xFFFF minus the 16-bit sum of the 12 bytes before

high score, 40 or 32 bytes  +0    initials, zero-terminated
                            +0x18 score, 64-bit (40-byte record) or 32-bit (32-byte record)
                            then  check word: 0xFFFF minus the 16-bit sum of all bytes before it
```

A record whose check does not hold is not used: the game reads an adjustment through
`sys_adjustment_get_value`, which returns the default when the check byte is wrong or
the value is outside the descriptor's minimum and maximum. Each map therefore declares
the three arrays as repeating entries of `_metadata.validation.checksum`. `repeat`
counts upwards from the lowest address, so `{#}` 1 is the record with the highest ID;
each entry's `_notes` give the relation.

The high-score record is 40 bytes with 64-bit scores on Ghostbusters, Game of Thrones
and KISS, and 32 bytes with 32-bit scores on Whoa Nellie, Wrestlemania, Primus and
Pabst Can Crusher (`sys_hstd_reset_score` stores the default score with a 64-bit or a
32-bit store, and `sys_hstd_validate_hstd_table` sums 0x20 or 0x1C bytes). The player
scores in `game_state` have the same width on every program read; it is taken from the
load in `sys_score_get_player_score`.

## Adjustments

`adjustment_table` has one 32-byte descriptor per adjustment ID: the record's address,
default, minimum, maximum, step, the name (a pointer to its four language strings; the
maps use the English one) and a display type. `adjustment_type_table` gives each
display type an option list (message IDs) or a print function. From those:

- A setting with an option list is an `enum` (NO/YES, the replay types, ...); lists
  that several settings use are shared through `_metadata.values`. Custom Message has
  no CHANGE entry: choosing it opens the message editor and is never stored.
- Any other setting is an `int` with the descriptor's `min`, `max` and `default`, and
  `multiple_of` from its step when all three are multiples of it. (Game of Thrones
  1.37 ships Replay Level #2 at a default that is not a multiple of its step, so there
  the step is no constraint.)
- The print function was run for every value of a small range, and for the edges and
  every constant it compares against of a large one. A value it prints as a fixed
  text is a `special_values` entry (Ball Save Time 0 is NO BALL SAVES); when every
  value is a text the setting is an `enum` (Game Pricing, Ticket Dispenser). A `%`
  format gives `suffix`, a seconds or M:SS format `units`.
- Score-valued settings (replay levels, champion thresholds) are stored divided by ten
  on Ghostbusters 1.17 and Game of Thrones 1.37: their print function passes the value
  times ten to the format. Those fields have `scale` 10; their limits are the stored
  value's, as everywhere. The other programs print the stored value.
- Whoa Nellie, Primus and Pabst Can Crusher keep Replay Type's four-entry list but allow
  only the value 1; there it is an `int` from 1 to 1 with `special_values` naming it
  FIXED.

The service menu's own lists give the sections: *Standard Adjustments* is
`framework_adj_spi_table`, *Feature Adjustments* the range of IDs the game's feature
menu passes on, both in menu order. IDs no menu
lists (volume and speaker settings, install-time settings) are in *Other Adjustments*
in ID order. The menu hides some entries at run time depending on other settings; the
maps list them all.

## Audits

`audit_display_table` lists what the audit menus can show: a name and either an audit
ID (`audit_table` gives its record) or a function that computes a ratio or an average
from other audits. Only the first kind is in the maps. Sections follow the menus
(*Earnings Audits* `framework_aud_earn_table`, *Standard Audits*
`framework_aud_spi_table`, *Feature Audits* the game's range); the rest are in *Other
Audits*, which on Ghostbusters and Game of Thrones includes eight entries named HIDDEN
AUD FOR ... (ball and game times, play counts). A map field reads the total at +0.

On Whoa Nellie 1.55, Primus 1.03 and Can Crusher 1.01 the feature audit menu's range
is empty in the program (first ID 78, last 47), so the 30 audits it would list are in
*Other Audits*.

## High scores and champions

`hstd_entry_table` lists the entries: Grand Champion and High Score #1–#4 are
`high_scores`, the rest `mode_champions`. An entry with a print function of its own
holds a count, not a score, and is declared as `counter` (Ghostbusters' Loopin Supers
Champion prints `%llu LOOP...`, the Combo Champion of KISS and Wrestlemania
`... COMBO...`).

## Game state

| field | symbol |
|---|---|
| `player_count`, `current_player`, `current_ball` | `total_players`, `player_up`, `ball_in_play` |
| `scores` | `player_scores`, or the first four values of `player_scores_buffer` (Ghostbusters, Primus 1.04, Can Crusher 1.02) |
| `credits` | `cd_default_credit_block_ram` + 4 |
| `game_over` | bit 0x10 of `sys_gs_flags` |
| `free_play`, `ball_count`, `max_credits` | the adjustment records Free Play, Balls Per Game, Credit Limit |

`game_over` was right in attract and in play on the two games read on a machine. How
it behaves across a restart from the match screen has not been measured.

## The `.nv` file

PinMAME's `.nv` file for a SPIKE 1 set is **not** an image of this memory and has no
fixed size or offsets. It is a container of the game's own save files followed by the
CPU board's two EEPROMs:

```
"S1ST" version
u32 length, then "S1NV" version and a list of files:
    kind (1 file, 2 directory, 3 removed), u16 path length, path, u32 length, bytes
u32 length, then the EEPROMs: u16 bus address, u32 size, bytes
```

The files are `/data/nv/<game>/<section>/<8-digit version>` with a `.crc32` file
beside each (the file's CRC-32, little-endian), for the sections `FRRAM`, `LKRAM`,
`NOV_NVRAM`, `NVM`, `NVRAM`, `PIN_NVRAM`, `PTRAM`, `SYS_NVRAM` and `node_diag`. The game
keeps two to four versions of a section and numbers them upwards, so the newest version
whose CRC holds is the current one. Four files measured 203,190 to 250,062 bytes.

A section file is a list of tagged chunks (`NFI2` header, one `NSEC`, then `NDAT` and
`NMEM` chunks, each with a 32-bit id). `LKRAM` holds three `NMEM` arrays, and they are
the three record arrays above, record for record:

| chunk id | element | holds |
|---|---|---|
| `0xEDFEA13D` | 8 bytes | adjustment records |
| `0x242B9532` | 16 bytes | audit records |
| `0xEE0420DD` | 40 bytes | high-score records |

Element *k* is record ID *k* (element 0 is not a record), so the file runs upwards
where memory runs downwards. A map's three validation entries already describe the
arrays in memory (`start`, `repeat.count`, `repeat.step`), which is enough to read a
`.nv` through an unchanged map: for an address inside an array,

```
element = count - (address - start) / step        (integer division)
offset  = (address - start) % step
```

and the field is at `element * step + offset` in the chunk whose elements are `step`
bytes and number `count + 1`. `game_state` is in no file.

This was checked on Ghostbusters LE 1.17 (two saves from PinMAME's emulator: all 175
adjustment, 190 audit and 14 high-score checks hold, every adjustment is inside its
limits) and Game of Thrones LE 1.37 (a save from a machine that had been played: 158,
206 and 17 checks hold, and the four audits and five high scores compared are the ones
read from the game's memory). The chunk ids are the same on both.

buffdriver implemented the rule independently and ran it on saves of played games
through these maps (pull request #212, 2026-12-16): KISS LE 1.41 (158, 200 and 9 checks
hold), Can Crusher 1.01 and Whoa Nellie 1.55 (117, 99 and 5 each) and Primus 1.03 (119,
99 and 5), and all 497 audit totals in the files equal the ones in the games' live
memory. The last three keep 32-byte high-score records, so both record sizes are
covered; the id of the 32-byte chunk was not reported. Not checked: adjustment and
high-score values of those four against the service menu, and what the other sections'
chunks hold.
