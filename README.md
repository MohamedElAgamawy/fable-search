# Fable search

Search 313 of Aesop’s fables by word, question or exact phrase.

**[Try it](https://mohamedelagamawy.github.io/demos/search/)**

[![Fable search](https://mohamedelagamawy.github.io/img/search.webp)](https://mohamedelagamawy.github.io/demos/search/)

## What it does

- **Finds word forms**: “running” also finds “runs” and “run”
- **Better results first**: a fable ranks higher when your words stand close together
- **Exact phrases** when you put words in quotes

Built with React, TypeScript and Vite.

## Run it on your computer

You need Node.js 24 or newer.

```
npm install
npm run dev
```

`npm test` checks the rules, and `npm run build` makes the files for a web server.

## How it works

`src/engine.ts` reads every fable once and remembers where each word stands. `src/stem.ts` cuts words to their stem with Porter’s algorithm.

## Where it comes from

The first version was a C# program. This is a new version for the web, and none of the old code is here.

I made this version in 2026 with AI assistance. It isn’t client work.

## Credits

The fables are George Fyler Townsend’s translation from 1867 (public domain).
