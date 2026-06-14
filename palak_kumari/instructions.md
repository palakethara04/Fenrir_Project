# palak_kumari: Spinly Online Gaming Website Build

**Category:** Web Development

---

## Context

Spinly is a new browser gaming startup. Spinly needs a public website where a visitor opens a page and plays a casual HTML5 game inside the browser with no download step and no install step. This milestone covers the front end only, built as a static site with no server behind it. The audience is a visitor who wants to start a short game in the browser without an account.

This milestone delivers a static front end that runs by opening a file in a current desktop browser, runs in a current mobile browser, and also runs from a free static host. The deployment target is the web. Back end work, account work, and payment work are out of scope for this milestone.

---

## Project Information

| Field | Details |
|---|---|
| Project ID | palak_kumari |
| Category | Web Development |
| Project Type | Browser Game Portal |
| Client / Brand | Spinly |
| Platform / Medium | Static web, HTML5 with CSS3 with ES6 JavaScript, desktop browser plus mobile browser |
| Deliverable Type | .zip archive plus a live URL |
| Primary Goal | Ship 4 linked pages that let a visitor browse 24 game cards then play 3 working HTML5 games. |

---

## Main Goal

Deliver a static responsive front end of 4 linked pages that lets a visitor browse a catalogue of 24 game cards, filter the catalogue by 6 categories, open a game page, then play 3 working HTML5 games inside a game stage.

1. A home page with the spin wheel, a category row, and a grid of 24 game cards.
2. A library page with a category filter that runs on the client.
3. A game page that loads a working game into a stage for 3 of the 24 entries.
4. An about page that describes Spinly.

---

## About Spinly

Spinly is a one person browser gaming startup. Spinly has no existing website, no logo file, and no color palette before this milestone. This brief defines the palette, the typography, and the layout that the build establishes.

**Brand identity:** dark interface, #FFA0CC primary accent, #FFD66B secondary accent.

---

## Requirements

The worker builds a static front end of 4 HTML pages that share a header and a footer, present a catalogue of 24 game cards, and load 3 working games into a game stage.

### Core Functionality

1. The site contains exactly 4 HTML pages at the archive root: index.html, library.html, play.html, about.html.
2. The header appears on all 4 pages. The footer appears on all 4 pages.
3. The home page presents a grid of exactly 24 game cards.
4. The library page filters the 24 cards by 6 categories on the client with no page reload.
5. The game page loads a working game into a stage for 3 of the 24 entries.
6. The remaining 21 entries load the game stage with the message This game is not available yet.

### Stack

- The site uses HTML5, CSS3, and JavaScript at the ES6 level.
- The site uses no back end, no database, and no server side code.
- The site uses no paid library. Any third party game code carries an MIT license.
- The site persists visitor state to browser localStorage only.

### Header

Present on all 4 pages.

- Header height is 64px at a viewport width of 1280px.
- Header height is 56px at a viewport width of 375px.
- The header shows the text logo Spinly at the left at font size 24px in color #FFA0CC.
- The header shows a search input at the center at width 360px at a viewport width of 1280px with placeholder text Search games.
- The header shows 3 navigation links at the right labelled Home, Library, About at font size 16px.
- The header background color is #1A0F2E.
- The header stays fixed to the top of the viewport during scroll.

### Footer

Present on all 4 pages.

- Footer minimum height is 80px.
- The footer background color is #1A0F2E.
- The footer text color is #A89AB8.
- The footer shows the copyright line © 2026 Spinly.
- The footer shows 3 links labelled Home, Library, About.

### Home Page (index.html)

- A hero area sits below the header at height 320px at a viewport width of 1280px.
- The hero area contains the spin wheel at 320px by 320px in the center.
- The hero area shows a primary button at height 44px, background #FFA0CC, text color #1A0F2E, corner radius 8px.
- A category row sits below the hero area with 6 category chips labelled Action, Puzzle, Arcade, Racing, Sports, Adventure.
- Each category chip height is 36px with corner radius 18px.
- A game grid sits below the category row with exactly 24 game cards.
- The game grid renders 4 columns at a viewport width of 1280px.
- The game grid renders 3 columns at a viewport width of 800px.
- The game grid renders 2 columns at a viewport width of 375px.
- The game grid gap is 16px.

### Game Card

Used on the home page, the library page, the related row.

- Each card shows a thumbnail image at a 16:9 aspect ratio at the top.
- Each card shows a title under the thumbnail at font size 16px at weight 600.
- Each card shows a category label under the title at font size 13px in color #A89AB8.
- Each card background color is #2D1F44.
- Each card corner radius is 12px.
- On pointer hover the card moves up by 4px through a translateY transform.
- Each card links to play.html.

### Library Page (library.html)

- A filter rail sits at the left at width 220px at a viewport width of 1280px and lists the 6 categories as vertical items.
- At a viewport width of 375px the filter rail collapses into a single dropdown control.
- Selecting a category filters the grid on the client with no page reload.
- The library page game grid shows the full set of 24 game cards before any filter is applied.
- A sort control offers 2 named values labelled A to Z, Newest.

### Game Page (play.html)

- A game stage sits below the header at width 800px at a viewport width of 1280px.
- The game stage height is 600px at a viewport width of 1280px.
- The game stage scales to 100 percent of its container width at a viewport width of 375px.
- A game title sits below the stage at font size 28px.
- A description paragraph sits below the game title.
- A Fullscreen button sits below the description at height 40px that expands the game stage to the viewport.
- A related row sits below the description with 4 game cards.

### Playable Games

Exactly 3 of the 24 catalogue entries load a working game into the game stage on play.html.

- The Sky Hopper game runs in the stage to a game over state.
- The Cosmic Pop game runs in the stage to a game over state.
- The Maze Quest game runs in the stage to a win state.
- The remaining 21 catalogue entries load the game stage with the message This game is not available yet.

### Spin Wheel Mechanic

Present on the home page.

- The spin wheel sits in the hero area at the center of the page below the header.
- The wheel has 8 segments labelled Action, Puzzle, Arcade, Racing, Sports, Adventure, Strategy, Quiz.
- The wheel center carries a SPIN button at width 130px by 130px.
- On press, the wheel animates between 1500 milliseconds and 3000 milliseconds, easing out to the selected segment.
- The selected segment is picked by weighted random where the weight per genre equals 1 divided by (1 plus the visitor's plays of that genre in the last 30 days as stored in localStorage).
- The wheel landing on a segment opens play.html for a game tagged to that genre.

### Diversity Score

Present on the home page next to the spin wheel.

- The diversity score reads as a single number expressed in percent.
- The diversity score formula equals (count of unique genres played in the last 30 days divided by 8) multiplied by 100.
- The diversity score persists across page reloads using browser localStorage under the key `gr_diversity_score`.
- The diversity score updates after every game completion on play.html.

### Tier Badge

Present on the home page below the diversity score.

- The tier badge displays 1 of 5 named tiers based on the diversity score percentage.
- Beginner Explorer: 0 to 20 percent.
- Curious: 20 to 40 percent.
- Adventurous: 40 to 60 percent.
- Renaissance Player: 60 to 80 percent.
- Genre Master: 80 percent and above.

### Spin History

Present on the home page below the tier badge.

- The spin history list shows the 10 most recent spins.
- Each list row shows the spin date, the genre name, and the game name.
- The list persists across page reloads using browser localStorage under the key `gr_spin_history`.

### Daily Spin Counter

Present on the header pill on every page.

- The streak number increments by 1 once per calendar day on the visitor's first spin of that day.
- The streak resets to 0 if a calendar day passes with no recorded spin.
- The streak persists across page reloads using browser localStorage under the key `gr_streak_count`.

### Local State (browser localStorage)

The site persists visitor state to browser localStorage under the following keys:

- `gr_streak_count`: integer, the current daily spin streak.
- `gr_diversity_score`: integer 0 to 100, the current diversity score percentage.
- `gr_spin_history`: JSON array of objects, each object carries date, genre, game.

All localStorage reads and writes sit inside a single JavaScript module so the storage layer can be swapped without touching page code.

### Responsiveness

- The site uses 3 breakpoints: a mobile range below 768px, a tablet range from 768px to 1023px, a desktop range at 1024px upward.
- No page shows a horizontal scrollbar at a viewport width of 360px.
- Each interactive control has a tap target of at least 44px by 44px at a viewport width of 375px.

### Accessibility

- Every image element carries an alt attribute.
- Every interactive control is reachable through the Tab key in reading order.
- Body text against the base background measures a contrast ratio of at least 4.5 to 1.
- All animations respect the prefers-reduced-motion media query.

### Performance

- Each page loads with a total image weight of at most 2 MB.
- Each thumbnail file is at most 400px wide.

> Rule for this section: every requirement above is testable against a fixed value. The palette, the pixel sizes, the counts, the file names, and the localStorage keys are the source of truth for the rubric.

---

## Visual & Technical Specs

### Dimensions / Sizing

- **Header height:** 64px at a viewport width of 1280px, 56px at a viewport width of 375px.
- **Hero area height:** 320px at a viewport width of 1280px.
- **Search input width:** 360px at a viewport width of 1280px.
- **Category chip:** 36px height with an 18px corner radius.
- **Game grid gap:** 16px.
- **Game card corner radius:** 12px.
- **Game card thumbnail:** 16:9 aspect ratio.
- **Game stage:** 800px wide by 600px tall at a viewport width of 1280px.
- **Primary button height:** 44px.
- **Fullscreen button height:** 40px.
- **Footer minimum height:** 80px.
- **Thumbnail maximum width:** 400px.
- **Tap target minimum:** 44px by 44px at a viewport width of 375px.

### Typography

| Usage | Font | Notes |
|---|---|---|
| Headings | Poppins weight 600 | |
| Body | Inter weight 400 | Body base font size 16px, line height 1.5 |

### Colors

| Purpose | Color name | Hex |
|---|---|---|
| Base background | Base | `#1A0F2E` |
| Surface background | Surface | `#2D1F44` |
| Primary accent | Primary | `#FFA0CC` |
| Secondary accent | Secondary | `#FFD66B` |
| Primary text | Text | `#F8F4FC` |
| Muted text | Muted | `#A89AB8` |


**Color rules:**
1. Every background value and every accent value on every page is one of these 6 hex values.
2. No seventh background value or accent value appears anywhere.

---

## Technical Requirements

- **Engine / Framework:** none, the site uses vanilla HTML5, CSS3, and JavaScript.
- **Language:** HTML5, CSS3, JavaScript at the ES6 level.
- **Platform / Target:** static web, a current desktop browser, a current mobile browser, responsive from a 360px width upward.
- **Render Pipeline:** n/a
- **Storage:** browser localStorage only. No server, no database, no server side code.
- **Code quality:** code carries comments and sits in named folders for HTML, CSS, JavaScript, assets.

### Allowed Tech Stack
1. HTML5 for markup.
2. CSS3 for styling.
3. JavaScript at the ES6 level for behavior.
4. Third party game code that carries an MIT license.

### Not Allowed
- Paid library.
- Back end, database, or server side code.
- Authentication or visitor accounts.

---

## Design Direction

**Do:**
- Use only the 6 named hex values for every background and every accent.
- Keep the base background at #1A0F2E across the 4 pages.
- Apply #FFA0CC as the primary accent. Apply #FFD66B as the secondary accent.

**Do not:**
- Introduce a seventh background value or accent value.
- Replace the named fonts Poppins or Inter with other fonts.

---

## Reference Materials

| Asset | File |
|---|---|
| Home page mockup | `reference_image.png` |
| Placeholder thumbnails | `assets/` placeholder image set |

**How to use these references:** Match the home page layout, the palette, and the typography shown in reference_image.png. Use the bundled placeholder thumbnails for the 24 game cards. Where a placeholder image is wider than 400px, scale it down to meet the thumbnail width limit.

---

## Deliverables

| # | Item | Format | Notes |
|---|---|---|---|
| 1 | Source archive | `.zip` | Named spinly_site.zip, holds every HTML file, every CSS file, every JavaScript file, every image asset |
| 2 | The 4 HTML pages | `.html` | index.html, library.html, play.html, about.html at the archive root |
| 3 | The 3 working games | wired into play.html | Sky Hopper, Cosmic Pop, Maze Quest |
| 4 | README | `.md` | Lists the local run steps, the 3 playable game names, the live URL |
| 5 | Live URL | URL | Serves the site from a free static host such as GitHub Pages, Netlify, Vercel |

### File Naming Convention

The 4 HTML pages use the exact names index.html, library.html, play.html, about.html. The source archive uses the exact name spinly_site.zip. The setup file uses the exact name README.md. Asset file names and script file names use lowercase letters with hyphens between words and no spaces.

```
lowercase-with-hyphens.ext
```

Rules:
- Use lowercase letters.
- Use a hyphen between words.
- No spaces.

### Folder Structure

```
spinly_site/
    index.html
  library.html
  play.html
  about.html
  css/
  js/
  assets/
  README.md
```

---

## Build / Export Specifications

- **Build:** a .zip archive named spinly_site.zip that holds every HTML file, every CSS file, every JavaScript file, every image asset.
- **Source files:** the HTML, the CSS, and the JavaScript sit inside the archive in named folders for HTML, CSS, JavaScript, assets.
- **Live deployment:** 1 live URL that serves all 4 pages from a free static host such as GitHub Pages, Netlify, Vercel.

---

## Scope Boundaries

### DO
- Build a static front end of 4 linked pages.
- Wire the 3 named games Sky Hopper, Cosmic Pop, Maze Quest into play.html.
- Use the bundled placeholder thumbnails for the 24 game cards.
- Persist visitor state to browser localStorage only.

### DO NOT
- No visitor account, no login flow, no sign up flow.
- No back end, no database, no server side code.
- No payment flow, no in app purchase, no checkout.
- No game build beyond the 3 named games Sky Hopper, Cosmic Pop, Maze Quest.
- No native mobile application for any app store.
- No multiplayer feature, no network play, no leaderboard server.
- No content management system, no admin panel.
- No advertising script, no tracking script.
- No page beyond the 4 named pages.
- No original artwork commission. Thumbnails use the placeholder image set bundled in the assets folder.

---

## Tool Requirements

- **Required tools:** the task is tool agnostic. The worker uses any code editor.
- **Runtime:** a current desktop browser. A current mobile browser.
- **Forbidden:** paid library.

---

## Quality Control / Pre-Submission Checklist

Before submitting, confirm all of the following:

1. [ ] The header logo text reads Spinly.
2. [ ] The footer copyright line reads © 2026 Spinly.
3. [ ] Every background value on every page is one of the 6 named hex values.
4. [ ] Every accent value on every page is one of the 6 named hex values.
5. [ ] The 4 pages use the exact names index.html, library.html, play.html, about.html at the archive root.
6. [ ] The files sit in the folder structure with the 4 pages at the archive root.
7. [ ] No errors appear in the browser console on any of the 4 pages.
8. [ ] No page shows a horizontal scrollbar at a viewport width of 360px.

---

## Acceptance Checklist

The delivery is complete only if every item passes.

1. [ ] All 4 pages open in a current desktop browser with 0 errors in the browser console.
2. [ ] The 3 named games each reach their end state during play.
3. [ ] No page shows a horizontal scrollbar at a viewport width of 360px.
4. [ ] Every background value and every accent value on every page is one of the 6 named hex values.
5. [ ] The live URL serves all 4 pages.

---

## Evaluation Criteria

The project will be evaluated against the following points:

- Every background value and every accent value is one of the 6 named hex values.
- The home page game grid shows exactly 24 game cards.
- The Sky Hopper game reaches a game over state. The Cosmic Pop game reaches a game over state. The Maze Quest game reaches a win state.
- No page shows a horizontal scrollbar at a viewport width of 360px.
- Every image element carries an alt attribute.
- Body text contrast against the base background is at least 4.5 to 1.

---

## Developer's Choices

| Decision | Accepted Options |
|---|---|
| Sky Hopper game source | An MIT licensed implementation the worker writes or adapts |
| Cosmic Pop game source | An MIT licensed implementation the worker writes or adapts |
| Maze Quest game source | An MIT licensed implementation the worker writes or adapts |
| Placeholder thumbnail images | Any bundled placeholder set within the 400px width limit |
| Spacing where no value is fixed | Worker judgement |

---

## Delivery Terms

- **Revisions included:** 1 round of revisions.
- **Allowed revision types:** layout values, palette values, font values, game wiring.
- **What does not count as a revision:** a full redesign, an expansion of scope beyond this brief.
- **Delivery method:** a .zip archive named spinly_site.zip plus a live URL on a free static host.

---

## Final Goal

Success is a static front end that a visitor opens in a current browser, where the visitor reads a home page that shows the spin wheel and a grid of 24 game cards, filters the catalogue by 6 categories on the library page, opens a game page, then plays the Sky Hopper game, the Cosmic Pop game, or the Maze Quest game to its end state. The site shows no console error on any of the 4 pages, shows no horizontal scrollbar at a 360px width, and uses only the 6 named hex values for every background and every accent. The visitor reaches the same site from a live URL on a free static host.
