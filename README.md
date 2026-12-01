# Five Borough Killer

A Clue-style detective game set across New York City’s five boroughs, inspired by Season 2 of Dexter: Resurrection. Catch the killer before they strike in every borough.

A killer is mailing postcards to the NYPD, one from each borough, and each one ends with a body at 3 AM. You have five nights to work out where they’ll strike next and who they are.

Read the clues on each night’s postcard, drive between real NYC spots like Yankee Stadium and Rockaway Beach, and stake out the right one before the clock runs out. Every scene adds evidence, so you can rule out suspects until only one is left. Watch out for fake chalk marks, chase the killer when you catch them in the act, and keep the city’s panic down or the mayor takes you off the case.

Built in one evening at [AI Dev Game Night](https://ai-dev.deeplearning.ai/agenda/game-night), the Day 1 evening session of DeepLearning.AI's AI Dev conference (November 30, 2026). Teams picked a map, built a playable browser game with AI coding tools, and pitched it with a trailer on the LED screen. This one uses the NYC map.

## Play

It's a single HTML file with no build step or dependencies.

- Open `index.html` in any modern browser, or
- Play it online via GitHub Pages (if enabled for this repo).

## How to play

Every game shuffles the borough order, the killer and their targets, so no two runs are the same.

### The night

Each night runs from 11:00 PM to 3:00 AM in one borough, and you start at the precinct. Everything you do costs time:

- **Drive** to a spot on the map: 10+ minutes, depending on distance
- **Look around** a spot: 40 minutes
- **Check a suspect's alibi**: 30 minutes (from night 2)

Pick a pace before you start. On **Relaxed** the clock only moves when you act. On **Normal** you get 10 seconds to think before the clock starts running, and on **Frantic** you get 5.

### Find the spot

The killer's postcard narrows down tonight's spot: a park, a subway station, a landmark, on the waterfront or not, a certain train line, or a park over 500 acres. At 1:00 AM a text from an unknown number adds another clue.

When you look around a spot, you'll find one of these:

- **Nothing**, so you can cross it off
- **Chalk marks and an unsmoked cigarette**, meaning someone's been casing it, and witnesses may tell you something about the killer
- **Fake chalk marks** (from night 2), so check that a spot fits the postcard before you trust it

From night 3, the killer watches for cops. If you're spotted casing their spot before 1:00 AM, they may switch to a new one.

### 3:00 AM

Wherever you're standing at 3:00 AM is your stakeout. If you picked right, you save the victim and the killer runs. You get to choose which way to chase them, so listen to the sound cue: a train braking, a splash, a trash can crashing over, metal rattling overhead. The cues usually point the right way, but not always. If you tackle them, you grab a strong clue.

If you picked wrong, someone dies.

### Catch the killer

The case file builds a killer profile from the evidence: coat, bag, height and more. Any suspect who doesn't fit is ruled out automatically. You can also mark a prime suspect and check alibis.

You can make an arrest at any time, and when only one suspect is left, the button names them. A wrong arrest is a strike, and two strikes ends the game. If you haven't made an arrest by the end of night 5, you have to name the killer.

### City panic

| Event | Panic |
|---|---|
| A victim dies | +30% |
| A wrong arrest | +30% |
| You save the victim | −10% |
| You tackle the killer | −10% |

At 50% panic, the commissioner cuts your overtime and you start each night at 11:30 PM. At 100%, the mayor hands the case to the FBI and you lose.

## Trailer

Open `trailer.html` for the game's animated trailer. Its play link opens the game.

## Files

- `index.html` — the whole game: markup, styles and script
- `trailer.html` — the trailer
