# stats

A TypeScript command-line program that reads football match results from a CSV file, counts the wins of one team and writes the result to an HTML file.

## Features

- Reads `football.csv` and converts each row into a typed match record
- Counts home and away wins for a team
- Writes the result to `report.html`; a console report class is also included

## Built with

- TypeScript and Node.js
- nodemon and concurrently

## Project structure

- `src/index.ts`: entry point; sets the CSV file and the team
- `src/CsvFileReader.ts`, `src/MatchReader.ts`: file reading and row conversion
- `src/Summary.ts`: combines an analyzer with a report target
- `src/analyzers/WinAnalysis.ts`: win count
- `src/reportTargets/`: console and HTML output
- `src/inheritance/`: earlier version based on inheritance, commented out for comparison with the composition approach
- `build/`: compiled JavaScript

## Getting started

The TypeScript compiler is not listed in `package.json`, so install it globally:

```bash
npm install -g typescript
npm install
npm start
```

`npm start` compiles in watch mode and runs `build/index.js` with nodemon. To run the committed build once, use `node build/index.js` from the project root.

To analyse another team, change the name in `src/index.ts`.

## Status and limitations

- Learning project from 2021, focused on TypeScript classes, interfaces and composition. It uses older library versions.
- The file name and the team are hardcoded, and the CSV file holds only a small sample of matches from 2018.
- The CSV reader splits on commas and does not support quoted fields.
