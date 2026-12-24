# Make weather the player can read

Players accept a hard storm when they had a sign and a chance to prepare.

## When to use

- Weather changes the game, and testers call it random.

## Inputs you supply

- A list of weather types and what each one changes.
- Your day length in minutes.

## Steps

1. Give each type one early sign that can be seen or heard.
2. Set the time between sign and weather longer than the quickest useful preparation.
3. Give each type one preparation and one effect the player can see afterwards.
4. Use a saved random seed so that you can replay the same week.
5. Play the week once and ignore the signs. Play it again and use them.
6. Compare the losses.

## The check

- Using the signs clearly reduces the loss.
- A new tester can name the sign after the second storm without being told.

## What to save

The seed, the table and both results.

## Worked example (made up)

Frost arrived ten seconds after its sign, but covering the garden took forty. Moving the sign to the evening before cut losses from eight plants to one on the same seed.
