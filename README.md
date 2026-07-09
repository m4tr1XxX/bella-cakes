# Bella's Cakes

Bella's Cakes is a mobile ordering app for a small custom-cake business. It lets customers order directly instead of calling or messaging back and forth: browse cake designs, request a custom cake, see the estimated price and pickup date, pay a reservation deposit, and track an order afterward.

This repository is the home of that project. You clone it once and build the app inside it.

## Who it's for

The primary user is **Maya**, a repeat customer on a mid-range Android phone. Every screen should work well for her first — small-to-mid Android devices, portrait and landscape — before anything else.

## Technology stack

- **React Native** with **Expo**
- **Android-first**

## What's in this repository right now

- **The project specification** — the front-end handoff that describes what to build, screen by screen, including the states each screen must handle and the design tokens to use. See [`docs/specifications/bella-cakes-front-end-specification.md`](docs/specifications/bella-cakes-front-end-specification.md).
- **Project scaffolding** — a `.gitignore` ready for React Native / Expo work, and a `LICENSE`.

That's it. This is the project's starting point, not the finished product.

## What's intentionally NOT here yet (and why)

- No Expo app, no `package.json`, no `src/`, no screens or components.

The application does not exist yet because **you build it.** The specification tells you what to build; the code is yours to create inside this repository as the project grows. Starting from an empty project — rather than one someone else already set up — is part of the work.

## Getting started

1. **Clone the repository** to your machine.
2. **Open the folder** in VS Code.
3. **Read the specification** at `docs/specifications/bella-cakes-front-end-specification.md`. It is the source of truth for what the app does.

From there, you initialize the Expo app inside this repository and begin building from the spec.

## Where things live

```
bella-cakes/
  README.md
  LICENSE
  .gitignore
  docs/
    specifications/
      bella-cakes-front-end-specification.md
```
