# Pokedex

A small Pokedex built with the Next.js App Router and [PokeAPI](https://pokeapi.co/).

**[Live demo](https://pokedex-nu-ecru.vercel.app/)**

## Features

Paginated Pokemon list with artwork, number and types. Each Pokemon has a detail page with height, weight, abilities, types and base stats. Data is fetched in server components.

## Stack

Next.js 14, React 18, TypeScript, Bootstrap 5, Axios

## Run locally

Create a `.env.local` file:

```bash
API_HOST=https://pokeapi.co/api/v2/
LIST_ITEM_COUNT=12
```

Then start the dev server:

```bash
npm install
npm run dev
```

The interface is inspired by the official [Pokedex](https://www.pokemon.com/us/pokedex).
