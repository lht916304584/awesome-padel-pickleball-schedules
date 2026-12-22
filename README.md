# Awesome Padel & Pickleball Schedules 🎾🥒

A curated, print-ready open-source collection of **zero-repeat-partner Padel Americano**, **Dynamic Mexicano**, and **Pickleball Rotating-Partner Round Robin** court rotation tables for club organizers, coaches, and weekend social mixers.

> Want to customize player names, enter live scores via a 4-digit Court PIN (no app install), show live standings on a clubhouse TV, or export white-label PDFs?
> Try the free browser generator at **[CourtBracket](https://courtbracket.com/?utm_source=github&utm_medium=awesome_schedules)** (free up to 8 players, no login required).

---

## 📋 Ready-to-Print Rotation Sheets

| Format | Players | Courts | Rounds | Sit-Outs / Round | Print Sheet | Interactive Tool |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **Padel Americano** | 8 | 2 | 7 | 0 | [8-Player 2-Court Sheet](./schedules/padel-americano-8-players-2-courts.md) | [Padel Americano Generator](https://courtbracket.com/padel-americano-generator?utm_source=github&utm_medium=awesome_schedules) |
| **Padel Americano** | 12 | 3 | 11 | 0 | [12-Player 3-Court Sheet](./schedules/padel-americano-12-players-3-courts.md) | [Padel Americano Generator](https://courtbracket.com/padel-americano-generator?utm_source=github&utm_medium=awesome_schedules) |
| **Padel Mexicano** | 8 | 2 | 7–8 | 0 | [8-Player 2-Court Mexicano Guide](./schedules/padel-mexicano-8-players-2-courts.md) | [Padel Mexicano Generator](https://courtbracket.com/padel-mexicano-generator?utm_source=github&utm_medium=awesome_schedules) |
| **Pickleball Round Robin** | 12 | 3 | 11 | 0 | [12-Player 3-Court Mixer](./schedules/pickleball-round-robin-12-players-3-courts.md) | [Pickleball Round Robin Maker](https://courtbracket.com/pickleball-round-robin-generator?utm_source=github&utm_medium=awesome_schedules) |
| **Pickleball Round Robin** | 16 | 4 | 15 | 0 | [16-Player 4-Court Mixer](./schedules/pickleball-round-robin-16-players-4-courts.md) | [Pickleball Round Robin Maker](https://courtbracket.com/pickleball-round-robin-generator?utm_source=github&utm_medium=awesome_schedules) |
| **10-Team Round Robin** | 10 teams | 2–5 | 9 | 0 | [10-Team 9-Round Schedule](./schedules/round-robin-10-teams-schedule.md) | [10-Team Round Robin Generator](https://courtbracket.com/round-robin-generator?utm_source=github&utm_medium=awesome_schedules) |
| **12-Team Double Elimination** | 12 teams | 3–4 | 22–23 matches | 4 R1 byes | [12-Team Seeded Double Elimination Bracket](./schedules/double-elimination-12-teams-bracket.md) | [Double Elimination Bracket Generator](https://courtbracket.com/double-elimination-bracket-generator?utm_source=github&utm_medium=awesome_schedules) |

---

## ⚡ Quick Format Cheat Sheet for Club Organizers

### 1. Padel Americano (Fixed Rotation, Individual Points)
- **Best for:** 8, 12, or 16 mixed-level social players (90–120 minutes).
- **How it works:** Every player partners with every other player **exactly once** (whist-balanced pairing). Matches are played to a fixed total of **16, 21, 24, or 32 points**. Every point your pair wins is added to your personal cumulative score.
- **Zero-dependency TypeScript/JS engine:** [`padel-americano`](https://www.npmjs.com/package/padel-americano) on npm.

### 2. Padel Mexicano (Dynamic Rank-Based Pairing)
- **Best for:** Competitive club nights where you want closer, tighter matches after Round 1.
- **How it works:** Round 1 is random; from Round 2 onward, players are sorted by live standings and paired by rank on each court (**`#1 + #3 vs #2 + #4`** on Court 1, **`#5 + #7 vs #6 + #8`** on Court 2, etc.).
- **Interactive tool:** [Padel Mexicano Generator](https://courtbracket.com/padel-mexicano-generator?utm_source=github&utm_medium=awesome_schedules).

### 3. Pickleball Rotating-Partner Round Robin (Social Mixer)
- **Best for:** Weekly open play, 2-hour club mixers, and community ladders (8–24 players).
- **How it works:** Games played to 11 (win by 1 or 2) or timed 12-minute rounds. For non-multiples of 4 (e.g., 9, 10, 13, 14 players), sit-outs are mathematically rotated so no player sits twice before everyone sits once.
- **Zero-dependency TypeScript/JS engine:** [`pickleball-round-robin`](https://www.npmjs.com/package/pickleball-round-robin) on npm.

---

## 🖨️ How to Use These Sheets Courtside
1. Open the `.md` sheet matching your player and court count.
2. Assign each arriving player a number (`P1` through `P12` or `P16`) on a clipboard.
3. Call out each round's court assignments — zero repeat partners guaranteed.
4. For live mobile scoring + TV leaderboard without manual tallying, paste your roster into [courtbracket.com](https://courtbracket.com/?utm_source=github&utm_medium=awesome_schedules).

## License
MIT — free to print, share, and adapt for any local club or community league.
