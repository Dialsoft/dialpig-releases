# DIALPIG release notes

> Pig: the dice game for The Major BBS v10
>
> By Wally Muharsky and Yannick Tessier (Tessier Technologies, 1992),
> Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section is shipped inside the package as
DIALPIG\DIALPIG.RLN.

## v2.0.2 (2026-12-26) Pig is back

> The dice game by Tessier Technologies, written anew for The Major BBS v10

Pig 1.01 ran on The Major BBS 6 and Worldgroup. This version has the same
rules and commands, on The Major BBS v10.

New
- **No activation code and no trial period.**
- **Nobody holds up the game.** A player who does nothing for 60 seconds loses
  the turn but keeps the points. After two such turns the others play on
  without them. 1.01 reminded a sleeping player every 7 seconds, forever.
- **Games start sooner**: as soon as everyone in the room has joined.
- **Score table with bars** (SCAN, and after each game), who has signed up and
  who is watching.
- **Ten best players** with games won, games played and best turn.
- **Settings screen** for the sysop (SETUP): winning score, clocks, how and
  when Mr. Pig plays, a key for players. Changes work at once.
- R, S and J are short for ROLL, STAY and JOIN.
- Colored title, big white dice, red ones for a seven.
- Installer, uninstaller and a manual that explains every setting.

Changed
- The first player of a game is drawn. 1.01 always let the highest channel
  number begin.
- When a player leaves and one is left, that one wins right away, and not only
  at the next roll.
- A player who hangs up in the middle of a turn no longer stops the game.
- Names with blanks work in whispers, and the full name always wins over the
  beginning of a longer one.
- The dice are fair: every number is exactly as likely as the others.
- Scores are in DIALPIG\DIALPIG.DAT, in a new layout. Scores of 1.x are not
  carried over.

## v2.0.1 (2026-12-26) Test version, never published

- Fixed in 2.0.2: the list of the ten best players could stop too early, at the
  first player with a different number of games won.
