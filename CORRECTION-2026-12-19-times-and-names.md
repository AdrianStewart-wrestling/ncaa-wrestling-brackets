# Correction: tech-fall times and 2001 names (December 19, 2026)

A follow-up to CORRECTION-2004-125.md.

## Tech-fall times printed as "0:00"
The source printed "0:00" as a placeholder. Each time below comes from a contemporary results source, which is recorded in that year's provenance file (or, for 2013, in the header comment of the results file).

| Year | Weight | Bout | Was | Now | Source |
|---|---|---|---|---|---|
| 2000 | 141 | DeFilippis over Flach | 19-3 0:00 | 19-3 5:34 | NCAA bout results as republished by Missouri Athletics |
| 2002 | 174 | Volkmann over Moore | 18-3 0:00 | 18-3 7:00 | Associated Press (ESPN.com) |
| 2003 | 184 | Wattenberg over Wilman | 15-0 0:00 | 15-0 6:40 | NCAA News, Mar 31 2003 |
| 2005 | 141 | Cooperman over Fisch | 23-8 0:00 | 23-8 7:00 | NCAA News, Mar 28 2005 |
| 2006 | 125 | Hazewinkel over Borges | 18-1 0:00 | 18-1 5:32 | NCAA News, Mar 27 2006 |
| 2006 | 165 | Hendricks over Busby | 25-8 0:00 | 25-8 6:15 | NCAA News, Mar 27 2006 |
| 2013 | 165 | Moreno over Massa | 17-2 0:00 | 17-2 5:56 | Michigan Athletics, Mar 22 2013 |

Not changed: 2013 heavyweight, Scherer over Telford, "Inj. 0:00". Telford defaulted before the match because of an injury from the first round, so 0:00 is correct.

## Names
- **2001:** 14 wrestlers on the wrestle-in pages were stored as "Last, First" (for example "Fronhofer, Carl"). They are now "First Last". As a result, **10 careers that had been split are rejoined**: Nathan Navarro, Trap McCormack, Jeremy Hart, Dennis Papadatos, P.J. Boccia, Carl Fronhofer, Jed Pennell, Greg Parker, Greg Eynon and Greg Schaefer. Tom Waldron, Ryan Hieber, David Tyner and Ryan Bonfiglio have only a 2001 appearance, so for them only the display name changes.
- **2006/125:** "Borges. Cory" is now Cory Borges (in the results and the printed draw lines).

## Effects and checks
- Careers: 13,691 to 13,681. No career ID was lost. Each retired ID is an alias that points to the merged career, so saved links still work. Career registry tests: 7/7 pass.
- Full replay of all 95 championships: only 2000, 2001, 2002, 2003, 2005, 2006 and 2013 change. In every year the placers and team totals are unchanged and there are no problems or warnings. In 2001 the engine's internal draw numbers at 157 and 165 are relabeled, because pigtail entrants are numbered alphabetically.
- No "0:00" tech-fall placeholders remain anywhere in the data.
- Cache bumps: seeds v10, careers v12, home-data v7.
