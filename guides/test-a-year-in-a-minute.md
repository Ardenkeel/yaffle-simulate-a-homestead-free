# Test a year in a minute

Some faults need a hundred days to appear. Let the computer play them.

## When to use

- The daily loop works and you plan to add seasons or animals.

## Inputs you supply

- Rules that can run without graphics.
- A simple automatic player that makes the same sensible choices each day.

## Steps

1. Start with the stores a new player really has. Run 365 days with a fixed seed and write one row per day. Then run a second year without filling the stores up. Stores that are lower at the end of each year than at its start will run out later.
2. Stop the run if any amount goes below zero or above its storage limit.
3. Plot each resource and look for lines that only climb or only fall.
4. Run ten more seeds.
5. Save halfway, load, and finish the year. Compare with the run that was not interrupted.
6. Fix one fault, then rerun the same seeds.

## The check

- No amount breaks its limits on any seed.
- The saved and loaded run ends exactly like the uninterrupted run.
- Break a rule on purpose once, to prove that the check notices.

## What to save

The seeds, the daily rows and the version tested.

## Worked example (made up)

On seed 4 the goat's feed reached minus 2 on day 211. Feed was removed before the stock was checked. After the fix all eleven seeds passed, and a deliberate error was caught.
