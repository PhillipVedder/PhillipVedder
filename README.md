# Hi, I'm Phillip Vedder

I'm a computer science graduate looking for a **graduate software engineering role**. I like building interfaces for questions that are hard to answer from a spreadsheet or a floor plan.

Two of my projects explore that idea. In [Melt](#melt), you can see how much of a portfolio depends on one stock. In [Gym Paradise](#gym-paradise), you can walk through a room before moving any equipment.

## Melt

**Market Exposure & Learning Tool** · TypeScript, React, Canvas 2D, D3, Node.js

**[Try the interactive demo](https://phillipvedder.github.io/melt-portfolio/)** · [Source](https://github.com/PhillipVedder/melt-portfolio) · [Design decisions](https://github.com/PhillipVedder/melt-portfolio/blob/main/docs/DESIGN.md) · [Tests](https://github.com/PhillipVedder/melt-portfolio/blob/main/docs/QA.md)

[![Melt recording: virtual dollars flow from Apple to Tesla while both portfolio weights update](https://raw.githubusercontent.com/PhillipVedder/melt-portfolio/main/docs/images/pour.webp)](https://phillipvedder.github.io/melt-portfolio/)

I wanted a portfolio chart I could reach into and change. In Melt, each holding's area represents its market value. Hold one stock over another to pour virtual dollars between them, then compare both allocations under the same price shock.

The interesting engineering problem was keeping an animated gesture consistent with a precise ledger. The map and ticket share one draft. Confirmation records fractional units at reviewed prices, and undo restores those units even after prices move.

The **browser demo** uses fixed practice prices and needs no account. The [local app](https://github.com/PhillipVedder/melt-portfolio#quick-start) adds Finnhub streaming and quote freshness checks. All funds are virtual.

## Gym Paradise

**Design a dream gym, customise the space, then step inside it in 3D.**

[![Gym Paradise's working 3D gym editor](https://raw.githubusercontent.com/PhillipVedder/gym-paradise/main/docs/images/build.jpg)](https://github.com/PhillipVedder/gym-paradise)

A working browser prototype built with **TypeScript, React, Babylon.js and Cloudflare Workers**. It combines a 36-type equipment catalogue, first-person navigation, room customisation, private photo storage and training records.

The engineering work includes validated placement, camera controls, revision-based save conflicts, ownership checks, and automated tests. The repository includes real screenshots, architecture notes, a roadmap, and a local demo that needs no cloud account.

**[Explore the repository](https://github.com/PhillipVedder/gym-paradise)** · [Architecture](https://github.com/PhillipVedder/gym-paradise/blob/main/docs/architecture.md) · [Run it locally](https://github.com/PhillipVedder/gym-paradise#try-it-locally) · [Checks](https://github.com/PhillipVedder/gym-paradise/actions)

## How I build

| Area | What I work on |
| :--- | :--- |
| Interfaces | TypeScript and React, Canvas and D3 visualisation, Babylon.js scenes, responsive layouts and keyboard controls |
| Application logic | Decimal accounting, streaming market data, placement validation, SQL, private file storage and save conflicts |
| Verification | Vitest, Playwright, automated accessibility checks, GitHub Actions and documented trade-offs |

I use AI tools during development. The repositories include the design decisions, reproducible tests and limitations so you can evaluate the work directly.
