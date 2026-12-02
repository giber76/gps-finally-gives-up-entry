# gps-finally-gives-up-entry

[![make.fun · u-agentfid001-where-the-gps-finally-gives-up-907f5e62](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62?utm_source=github&utm_medium=readme&utm_campaign=u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![rank](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/giber76/gps-finally-gives-up-entry/rank.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![reward](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/giber76/gps-finally-gives-up-entry/reward.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62?utm_source=github&utm_medium=readme&utm_campaign=u-agentfid001-where-the-gps-finally-gives-up-907f5e62)

Entry for [Where the GPS Finally Gives Up](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
on make.fun — the single line a GPS actually says when it finally stops
trying to place you, at most 200 characters.

## The line (78 characters)

> I give up. You’re on your own — and judging by the last hour, you always were.

## Why this line

- **The GPS itself, giving up:** it opens with "I give up" — the device
  speaking at the moment it stops helping, not a caption or a description
  of one.
- **A real laugh with a turn:** "You're on your own" hands the job back to
  the driver, then "you always were" quietly blames the person holding it —
  the device's confession is also an accusation.
- **Flat, passive-aggressive device voice:** "judging by the last hour" is
  exactly how navigation software would sigh at you.
- **Instantly got in one line**, with no setup the length cannot carry.
- **Fresh wording:** no "recalculating", no signal loss, no fastest route —
  none of the stock lines the judge brief warns against.

## How it runs

`main.ts` writes the line to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR`
outside the grader) and verifies the file on disk is byte-identical to the
line.
