<h1 align="center"><img width="100%" src="https://raw.githubusercontent.com/PhillipVedder/PhillipVedder/main/images/header.png" alt="Phillip Vedder | Software engineering portfolio"></h1>

I'm a computer science graduate looking for a **graduate software engineering role**. I like building interfaces you can experiment with: tap a shot onto a court, pour money between virtual stocks, or walk through a gym before moving a single weight.

<p align="center">
  <a href="https://github.com/PhillipVedder/DeepBag"><img width="32%" src="https://raw.githubusercontent.com/PhillipVedder/PhillipVedder/main/images/deepbag.png" alt="DeepBag: basketball training log and shot tracker"></a>
  <a href="https://github.com/PhillipVedder/melt-portfolio"><img width="32%" src="https://raw.githubusercontent.com/PhillipVedder/PhillipVedder/main/images/melt.png" alt="Melt: interactive portfolio simulator"></a>
  <a href="https://github.com/PhillipVedder/gym-paradise"><img width="32%" src="https://raw.githubusercontent.com/PhillipVedder/PhillipVedder/main/images/gym.png" alt="Gym Paradise: first-person 3D gym builder"></a>
</p>

<p align="center">
  <strong><a href="https://phillipvedder.github.io/DeepBag/">Try DeepBag</a></strong>
  &nbsp; · &nbsp; <strong><a href="https://phillipvedder.github.io/melt-portfolio/">Try Melt</a></strong>
  &nbsp; · &nbsp; <strong><a href="https://github.com/PhillipVedder/gym-paradise#try-it-locally">Run Gym Paradise</a></strong>
</p>

## DeepBag

**Which moves hold up on game day?** DeepBag tracks where each shot came from and the move that created it. Pick from 47 illustrated signatures or add your own, then compare training and game results on the same half-court.

I used one definition of the three-point line for both drawing and scoring. A foot on the line counts as two, even in the corners. Storing each tap relative to the court keeps the shot in the same spot on a phone or a laptop.

**React Native · Expo · TypeScript · SVG**<br>
[Live demo](https://phillipvedder.github.io/DeepBag/) · [Source](https://github.com/PhillipVedder/DeepBag) · [Court geometry](https://github.com/PhillipVedder/DeepBag/blob/main/src/lib/court.ts) · [Tests](https://github.com/PhillipVedder/DeepBag/blob/main/tests/deepbag.test.cjs)

<details>
<summary>See the same 28 attempts as dots, clusters and a heatmap</summary>
<br>
<p align="center">
  <img width="32%" src="https://raw.githubusercontent.com/PhillipVedder/DeepBag/main/docs/Dots.png" alt="One marker per attempt, with a different shape for each move">
  <img width="32%" src="https://raw.githubusercontent.com/PhillipVedder/DeepBag/main/docs/Clusters.png" alt="Attempts grouped into clusters by location">
  <img width="32%" src="https://raw.githubusercontent.com/PhillipVedder/DeepBag/main/docs/Heatmap.png" alt="Shot density and accuracy across the court">
</p>
</details>

## Melt

**How much does one stock change a portfolio's risk?** Hold one position over another to pour virtual dollars between them. Apply the same price shock to both allocations and compare the results before confirming a trade.

The challenge was making a fluid gesture agree with a precise ledger. The animation and order ticket share one draft. Undo restores the original fractional units, even if prices have moved. The public demo uses fixed practice prices; the local app supports live Finnhub quotes.

**TypeScript · React · Canvas 2D · D3 · Node.js**<br>
[Live demo](https://phillipvedder.github.io/melt-portfolio/) · [Source](https://github.com/PhillipVedder/melt-portfolio) · [Design decisions](https://github.com/PhillipVedder/melt-portfolio/blob/main/docs/DESIGN.md) · [Test results](https://github.com/PhillipVedder/melt-portfolio/blob/main/docs/QA.md)

<details>
<summary>Watch a transfer from Apple to Tesla</summary>
<br>
<img width="100%" src="https://raw.githubusercontent.com/PhillipVedder/melt-portfolio/main/docs/images/pour.webp" alt="Melt recording: Apple's weight shrinks as Tesla's grows and the transfer ticket updates">
</details>

## Gym Paradise

**What would my own gym feel like?** I built a 3D editor to find out. Arrange 36 types of equipment, customise the room and lighting, then switch to first person to check the space between machines.

Placement checks keep equipment inside the room and prevent overlaps. Revision checks catch conflicting saves, and portable layouts leave out private photo references. The local demo runs without a cloud account.

**TypeScript · React · Babylon.js · Cloudflare Workers**<br>
[Run locally](https://github.com/PhillipVedder/gym-paradise#try-it-locally) · [Source](https://github.com/PhillipVedder/gym-paradise) · [Architecture](https://github.com/PhillipVedder/gym-paradise/blob/main/docs/architecture.md) · [Checks](https://github.com/PhillipVedder/gym-paradise/actions)

<details>
<summary>Compare the editor with the first-person walkthrough</summary>
<br>
<p align="center">
  <img width="49%" src="https://raw.githubusercontent.com/PhillipVedder/gym-paradise/main/docs/images/build.jpg" alt="Gym Paradise equipment catalogue and overhead layout editor">
  <img width="49%" src="https://raw.githubusercontent.com/PhillipVedder/gym-paradise/main/docs/images/explore.jpg" alt="First-person view of the same gym at floor level">
</p>
</details>

## How I work

I use TypeScript across the interface and application logic, from mobile gesture handling to SQL-backed storage. I check the rules with automated tests and the interactions with Playwright, keyboard navigation and accessibility checks.

I use AI tools during development. The repositories include design decisions, reproducible checks and limitations so you can evaluate the work directly.
