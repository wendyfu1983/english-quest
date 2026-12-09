# English Quest

**A browser-based English reading comprehension and grammar quest game, built for my son, a 4th grader preparing for the ISEE (Middle Level).**

English Quest turns daily English practice into a small adventure. Kids explore a Quest Map of practice worlds, read original passages, answer ISEE-style multiple-choice questions, and earn coins and reward time along the way. It is original practice material. It is not an ERB product and does not predict official scores.

![Quest Map](screenshots/01-quest-map.png)

## Highlights

- **Quest Map with nine practice worlds.** Five School Practice worlds (Reading Forest, Grammar Castle, Punctuation Peaks, Word Wizard Tower, Review Cave) and four ISEE World sections (Verbal Reasoning, Quantitative Reasoning, Reading Comprehension, Mathematics Achievement). Each world offers three sets per day, and Set 3 is a challenge set.
- **AI-generated content.** An automated nightly job uses an AI model to review each learner's recent results and write new original passages, questions, and explanations. It tops up any skill that is running low on unseen questions. Every draft is validated before it is imported.
- **Adaptive difficulty.** Each world starts at the Lower band and moves up to Middle when recent accuracy is strong, then drops back if accuracy falls.
- **Review Cave.** Serves fresh variants of question groups the player previously missed.
- **Natural read-aloud.** Google Cloud Text-to-Speech (Chirp 3 HD) reads passages, questions, and feedback. The current sentence is highlighted as it plays.
- **Eye-friendly themes.** Cream, Sage Green, and Night themes, with layouts that adapt to desktop and iPad.

![Reading Comprehension](screenshots/02-reading-comprehension.png)

## Rewards that connect learning to play time

- **Earn reward time by doing well.** High accuracy on a completed set adds reward minutes, and low accuracy deducts some, with daily caps.
- **Quest Coins.** Earned through practice and spent on revives in some arcade games.
- **Automatic unlock through the home router.** When the child starts using reward time, a small helper program on a home Mac calls the UniFi Network API. It temporarily lifts the router rules that block YouTube and games on the child's computer. The balance counts down one minute per minute of play, and the helper turns blocking back on automatically when time runs out.
- **Parent dashboard.** Parents can see accuracy, pace, weak skills, and reward history for each child. An **Adjust reward time** button lets a parent change the remaining reward minutes, with an extra confirmation step.

![Parent dashboard](screenshots/05-parent-dashboard.png)

## Games

- **P-Type**, a typing game with its own TYPING entrance on the Quest Map. You type the words on incoming ships. It is free, unlimited, and does not use coins.
- **Game World**, a menu of games listed as horizontal rows, including Neon Zenith, Blaster Range, and ClassiCube (a block-building sandbox), plus a Poki portal that opens in a new tab. These games spend reward time while they are played, at the same rate as YouTube.

| Game World | P-Type typing game |
| --- | --- |
| ![Game World](screenshots/03-game-world.png) | ![P-Type](screenshots/04-p-type-typing.png) |

## How it runs

- **Self-hosted at home.** The app runs as a single Docker container on a home NAS. Progress syncs between devices through the home server, and the app falls back to offline play when the server cannot be reached.
- **Remote access.** Family members can reach it from outside the home through a Cloudflare Tunnel.

## Tech stack

- **Frontend:** plain HTML, CSS, and JavaScript, with no build step. It works on desktop and iPad browsers.
- **Backend:** Node.js with no npm dependencies. It serves the static app and a small JSON API, and stores player data as JSON files with atomic writes.
- **Deployment:** Docker (Node 22 Alpine image) with Docker Compose.
- **Voice:** Google Cloud Text-to-Speech (Chirp 3 HD).
- **Reward unlock helper:** Python, running on a home Mac and calling the UniFi Network API.
- **Content pipeline:** scheduled AI generation jobs with local validation before import.
- **Bundled games:** browser games such as ClassiCube, P-Type, Neon Zenith, and Blaster Range, several of them open source.

## Built with Grok Bot

English Quest is built and maintained by coordinating Grok Bot agents. One agent owns the app and its features, another handles deployments on the NAS, and others help with network and router configuration. Changes are built, tested, and shown for review before anything goes live.

Screenshots use a demo player profile with test data only.
