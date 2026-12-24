# Cap Sheet

**A data blog that answers NBA salary questions with interactive charts.** I collect the data,
clean it with Python, and build the charts and website with React and TypeScript.

**[Visit the live site](https://teghsingh123.github.io/cap-sheet/)**

## What's on the site

### [The Kuminga Line](https://teghsingh123.github.io/cap-sheet/kuminga-line/)

An article with interactive charts and a player search. It asks: has a former top-10 draft pick
ever fallen to the league's lowest veteran salary this fast and this young?

**The answer:** yes. Since 1991, there have been 41 cases of a former top-10 pick under 27 taking
a pay cut of more than half to sign for the minimum.
The youngest was Dragan Bender, at 21.

### [NBA Trade GM](https://teghsingh123.github.io/nba-trade-gm/)

A web app where you pick a team, build a trade, and see if the other team's AI general manager
takes the deal. Open it from the home page, right below The Kuminga Line.
([Code](https://github.com/teghsingh123/nba-trade-gm))

### In progress: a prediction model

When a player takes a pay cut down to the minimum salary, can a machine learning model predict
whether he'll be out of the league a year later? [Read the notes](data/posts/vet-min-model/README.md).

## What I did

- **Collected the data:** wrote Python scripts that gather over 30 years of NBA salaries,
  contracts, drafts and transactions from public web pages.
- **Found and fixed gaps:** my first salary file was missing 1,422 records, and adding them
  changed the article's answer.
- **Handled messy cases:** wrote rules to tell a new contract from a trade, a waiver claim or
  leftover money from an old deal, plus a script that checks the results against cases I verified by hand.
- **Built the site:** made the charts, player search and pages, and published them on GitHub Pages.
- **Tested models fairly:** compared each one with a simple guess, and trained only on seasons
  before the ones it was tested on.

## Built with

| Part | Tools |
|---|---|
| Website | React, TypeScript, D3, Vite |
| Data | Python, pandas |
| Machine learning | scikit-learn |
| Hosting | GitHub Pages |

## How it works

**Public web pages → Python scripts → data files → interactive charts**

The Python scripts do all the work ahead of time, so the site needs no server or database.

## For developers

To run the site, you need Node.js. The chart data is already included.

```
cd web
npm install
npm run dev
```

Then open http://localhost:5173/cap-sheet/

- `web/` is the website
- `data/` is the Python scripts and the data. [`data/README.md`](data/README.md) explains how to rebuild it.

## Data and limits

Data is from [Basketball-Reference](https://www.basketball-reference.com/) and
[RealGM](https://basketball.realgm.com/), plus a separate file of past salaries. Salaries end with the
2023-24 season, and money from contract buyouts isn't included. This is a student project and isn't
affiliated with the NBA.
