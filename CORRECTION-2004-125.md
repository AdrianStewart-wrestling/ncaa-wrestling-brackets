# Correction: 2004 / 125 lb (December 19, 2026)

Reported by Jason Bryant.

## What was wrong
- The WrestlingStats 2004 print shows three 125-lb wrestle-ins, but there were four. The missing
  pair is in the official NCAA News results (Mar 29, 2004):
  - Prelim: **Luke Eustice (Iowa) dec. Jose Leon (Boston U.), 6-0**. Eustice then beat Miramontes on printed line 31.
  - Consolation prelim: **Chris Helgeson (Northern Iowa) dec. Jose Leon, 19-12**.
- That print shows tech-fall times as "0:00". Five 2004 bouts had this placeholder.

## What changed
| File | Change |
|---|---|
| `historical-data/results2004.js` | Adds bouts 125:3001 and 125:3171; replaces 4 "0:00" times with NCAA News times (125 Ceballos–Watson 5:00, 125 final Powell–Ott 5:32, 149 Dietzen–Young 6:19, 141 Cooperman–Meltzer 6:46); 133 Lee–Dowty becomes "TF 19-4" (no time in any source found) |
| `historical-data/results2004-provenance.js` | Provenance for both new bouts and the five time fixes (the original printed text is kept) |
| `historical-seeds.js` | 2004/125 source note only; draw lines and seeds unchanged |
| `historical-careers.js` | Rebuilt. Jose Leon's existing career (C3444, Boston U. 2000-2002) gains 2004. Ten 2004/125 keys move with the new draw numbers. Every career ID is kept (no new IDs, no alias changes) |
| `home-data.js` | Rebuilt: 40,003 bouts, 24,893 appearances |
| `index.html`, `home.html` | Cache bumps: seeds v9, careers v11, home-data v6 |

## Checks
- Full replay of all 95 championships through the real engine: **only 2004 changes**. 2004 builds with no problems or warnings, and the 125 placers are unchanged.
- 2004/125 now shows 36 wrestlers and 4 wrestle-ins.
- Team scores: **Northern Iowa 28 to 28.5**, which now matches the NCAA Records Book (28½). Iowa stays at 82 (matches the Records Book): Eustice's wrestle-in win replaces the 64-line bye point he was credited before. No other team changes.
- Career registry tests: 7/7 pass. Homepage data rebuild: all 14 story claims verified.

## Not changed
- Seven "TF ... 0:00" placeholders in other years (2000, 2002, 2003, 2005, 2006 x2, 2013).
- Boston U. shows 1 point in 2004; the Records Book lists ½. This difference existed before and is unrelated to Leon, who lost both of his bouts.
- `SHA256SUMS` / `MANIFEST-SHA256.txt` were already out of date and were not regenerated.
