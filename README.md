# POTIFY Website

## Find your way in

| If you are… | Start here | Try this |
| --- | --- | --- |
| A visitor | [Read the public directory](src/directory.json) | Find a route matching a real visitor goal. |
| A developer | [Inspect observed routes](src/observed-routes.json) | Compare source paths with the destination a visitor reaches. |
| A contributor | [Explore the project tree](docs/DIRECTORY.md) | Report an unclear label with the actual destination. |

[Complete repository directory tree](docs/DIRECTORY.md)

## What did the visitor come here to do?

One person arrives for a book; another for a plant question. A homepage that sends both through the same unexplained doorway makes the project harder to love. The website directory is where those different intentions ought to become obvious.

Compare the [observed route list](src/observed-routes.json) with the [public directory](src/directory.json). A path in the source tells you how the application is arranged. A completed task requires a person to arrive at the right screen and be able to use it.

Choose one free destination. Record the entry label, the final page and the task you could actually complete without signing in. If a route comes back to the homepage, give that route and a description of what you expected to see.

**Website integration source and route directory.** Give visitors one reliable way to move from a POTIFY project to the next.

### Setup and usage

Use Node.js 24 for the included checks. Use Python 3 for the local static preview.

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory public
```

Open one project from the directory. Open http://127.0.0.1:8000/ in a browser. 

### Public destinations checked December 3, 2026

On December 3, 2026, signed-out requests to the main-domain Plant Doctor, Greenhouse, Vape God and Green Light Pay pages and the former Replit Reclaim endpoint returned 404. The entries below use the available public editions. [Start a plant assessment](https://potify-launch-room.wile-e-coyot.chatgpt.site/plant-doctor#doctor-workbench) to try the separate interactive Launch Room guide.

| Destination | First action |
| --- | --- |
| Plant Doctor · worked example | Compare two fictional observations for the same yellow leaf. |
| Greenhouse · public reference | Read how a sample quest awards Seeds. |
| Vape God · browser game | Start a practice round in the browser. |
| First Cycle edition | Open the free reading and listening edition. |
| Green Light Pay · simulation | Inspect a fictional payment and receipt. |
| Project Reclaim | Read how the scan works before connecting a wallet. |
| Official shop | Browse the product catalog. |

### Developer entry points

The public directory is accompanied by original website router, account screens, Greenhouse and community components, portal integration code and selected database schemas. Its public preview runs without a database. Explore `public/`, `reference/`, `src/`, `tests/` in the full tree.

### Verification

The public entry page returned HTTP 200 and rendered local content in Chromium at a 390 × 844 viewport.

```sh
node --test tests/project.test.mjs
```

### Release scope

The complete main website source is verified in the owner-controlled private repository. This public developer edition omits private account records, runtime configuration and operational data. Production and Replit parity remain unverified. Main-domain response and Replit listing for POTIFY Website, checked November 25. Public route destinations are also present in the First Cycle universe page. This newly authored integration guide is separate from the production application. The SHA-256 and public route patterns from the actual main website bundle are in src/observed-routes.json. Original website routing and selected Greenhouse, account, community and GLP integration source were recovered at b40b28683e548a04619f1e018814dd91aec1256d.

[Technical whitepaper](docs/WHITEPAPER.md) · [Marketing and sales plan](docs/MARKETING.md) · [Dated developer log](docs/BUILD-LOG.md)

Existing asset and code terms remain applicable. Public access to a recording, illustration, brand or manuscript does not itself grant commercial reuse rights.
