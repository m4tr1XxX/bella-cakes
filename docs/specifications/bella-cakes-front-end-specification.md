# Bella's Cakes Front-End Specification and Developer Handoff

*This is the developer handoff package carried forward from the design unit for the Bella's Cakes project. It is the specification you build the front end from. Everything your screens do should trace back to a behaviour named here. Read it the way this module taught you to read a spec: for the words that signal behaviour, and for the states each screen must handle.*

---

## The Project, in One Line

A mobile app that lets customers of Bella's Cakes, a small custom-cake business, order directly: browse designs, request a custom cake, see the price and pickup date, pay a deposit to confirm, and check an order afterward. Maya, a repeat customer on a mid-range Android phone, is the primary user. The app is built in React Native with Expo, Android first.

## What This Module Covers (and What It Does Not)

This module builds the **front end only**. The screens run, behave correctly, adapt across devices, and feel polished, but the data they show is placeholder data held in the screen for now (a hardcoded order, a fixed pickup date, a sample cake list). Storing real data, loading it, and securing it is the next module's work. Build every screen so that when the real data layer arrives, it slots into the states you already handle.

## Design Tokens (from the design unit)

Use the approved design system rather than picking values per screen:

- **Brand colour:** Bella's pink `#D6336C` for primary actions; a neutral grey scale for text and surfaces; a confirmed-green `#2B8A3E` for success states.
- **Type scale:** one scale across the app (heading, subheading, body, caption). Do not introduce new sizes per screen.
- **Spacing:** an 8-point spacing scale (8, 16, 24, 32).

## Target Devices

Bella's Cakes customers are on a range of Android phones, occasionally a tablet. Verify every screen against this baseline:

- Small phone, around 360 wide.
- Large phone, around 412 wide.
- Tablet, around 768 wide.
- Both portrait and landscape.

---

## Screens to Build

Build the three core screens below. Each specification is written to be read for its behaviour signals and its states.

### Screen 1: Home

The Home screen is Maya's starting point. It shows a short list of current cake designs and her most recent order at a glance.

> While the cake designs are loading, show a loading indicator. When the designs load, show them as a scrollable list, each with a name, an image, and a price. If Maya has a recent order, show a compact "Your recent order" card at the top with the cake name and status; if she has none, do not show that card. There is always a clear primary action, "Start a custom order", reachable with the thumb. When Maya taps a cake design, open its detail. When she taps "Start a custom order", open the custom-order screen. When she taps the recent-order card, open the order-status screen. If the designs fail to load, show an error message with a Retry button.

### Screen 2: Start a Custom Order

This screen lets Maya describe the cake she wants and attach a reference photo.

> The screen shows a form: a cake description field, an occasion field, a preferred pickup date, and a button to attach a reference photo. The "Request order" button stays disabled until the description and pickup date are filled in. When Maya attaches a photo, show a thumbnail of it with an option to remove it. After Maya taps "Request order", show a brief confirming interaction, then navigate to the order-status screen for the new request. If a required field is empty when she tries to submit, show an inline message next to that field rather than a blank failure.

### Screen 3: Order Status

This is the screen you built with in the lessons. It shows Maya her current order and where it is.

> While the order is loading, show a loading indicator. If Maya has no active order, show an empty-state message with a button to start a new order. When the order loads, show the cake name, the pickup date, the deposit status, and a status badge (Requested, Confirmed, Ready). If the status is Ready, show a "Ready for pickup" banner at the top. When Maya taps the order card, open the order-detail screen. If the order fails to load, show an error message with a Retry button.

---

## Folder Structure and Naming Conventions

Organise the project so a reusable piece lives in one place under one name:

```
src/
  screens/        one file per screen (HomeScreen.tsx, CustomOrderScreen.tsx, OrderStatusScreen.tsx)
  components/      reusable UI pieces (OrderCard.tsx, PrimaryButton.tsx, StatusBadge.tsx)
  hooks/           shared logic (useOrder.ts)
  theme/           the design tokens above (colors.ts, spacing.ts, typography.ts)
```

- Components in PascalCase (`PrimaryButton`); functions and variables in camelCase (`startCustomOrder`).
- One component per file, and the file named after the component.
- A piece used by more than one screen belongs in `components/`, placed there the first time you notice it is reusable.

## Out of Scope for This Module

- Real data storage, loading, and caching (next module).
- User sign-in and security (next module).
- Payment and GCash deposit handling (later module).
- Delivery, loyalty points, and a large catalogue with reviews.
