# Joshua Simpson · Developer Portfolio

My personal portfolio for game development and software projects. I built it with Next.js and React, styled it with Tailwind CSS, and used Framer Motion for transitions.

[Visit my portfolio](https://joshuasimpson.vercel.app) · [GitHub profile](https://github.com/Jsimpson7)

## Featured game: Stranded Leap

Dylan Johnson and I built this Unity platformer for our capstone. I worked on player movement, ledge grabs, and the double jump. One of the bugs I fixed could leave the player stuck at a ledge; I adjusted the collider setup and collision handling, then retested jumps and ledges across the affected areas.

## Run locally

With Node.js and npm installed, clone this repo and run:

```sh
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). Run `npm run build` to create a production build.

## Project layout

- `app/` contains the site’s pages and layouts.
- `components/` contains reusable UI components.
- `public/` contains static assets.
