# Pocket Grimoire (personal build)

A phone-friendly storyteller's grimoire for *Blood on the Clocktower*, made to run as a static site on GitHub Pages.

This is a modified build of **[Pocket Grimoire](https://github.com/Skateside/pocket-grimoire)** by Skateside ([pocketgrimoire.co.uk](https://www.pocketgrimoire.co.uk)), forked from [canahaic/pocket-grimoire](https://github.com/canahaic/pocket-grimoire). All credit for the original app goes to its authors. This build adds:

- a **rules engine** that plays along: it knows what everybody's ability does, and keeps the grimoire up to date;
- a **night helper** that steps through each night and works out what every character learns;
- **checks** for the setup and the grimoire, with one-tap fixes;
- rules logic for **every official character**, including the experimental ones, so custom scripts work;
- a **game log**, a **"Game so far"** view and an **end-of-game summary** you can share;
- **players' phones**: players join with a code and receive their character and night info;
- a **new storyteller guide** that walks you through your first game;
- **logic puzzles**: find the evil team, with exactly one answer each.

Blood on the Clocktower is a trademark of The Pandemonium Institute. This is an unofficial, non-commercial fan tool, made under the [Community Created Content Policy](https://bloodontheclocktower.com/pages/community-created-content-policy) and released under the GPL-3.0 licence (see `LICENSE`).

---

## Contents

- [Publishing the site](#publishing-the-site)
- [The pages](#the-pages)
- [Quick start](#quick-start)
- [How to use the app](#how-to-use-the-app)
  - [The layout](#the-layout)
  - [Setup](#setup)
  - [The grimoire](#the-grimoire)
  - [Grimoire tools](#grimoire-tools)
  - [The night order and the night helper](#the-night-order-and-the-night-helper)
  - [Answers: truth, tricks and lies](#answers-truth-tricks-and-lies)
  - [The day](#the-day)
  - [Deaths](#deaths)
  - [Game so far](#game-so-far)
  - [Ending the game](#ending-the-game)
  - [Players' phones](#players-phones)
  - [Info tokens, notes and jinxes](#info-tokens-notes-and-jinxes)
  - [Saving and moving a game](#saving-and-moving-a-game)
  - [Custom scripts and experimental characters](#custom-scripts-and-experimental-characters)
  - [Running a game your own way](#running-a-game-your-own-way)
  - [Puzzles](#puzzles)
- [Tips](#tips)
- [Building from source](#building-from-source)
- [Credits](#credits)

---

## Publishing the site

1. Put everything from the site package (`index.html`, `build/`, `player.html` and the rest) at the root of a GitHub repository.
2. In the repository: **Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`**.
3. After a minute or two the app is at `https://<your-name>.github.io/<repository>/`.

The official character icons come with the site (`build/img/roles/`, one per character), so it doesn't need the wiki to show them and works with a poor connection. GitHub's web uploader takes 100 files at a time, so upload the whole site in batches, each one into the repository root. An update only needs the files that changed.

To update, upload the new files over the old ones. Finish a game that's being played first: a game started in an older version can't be carried on in a new one if the rules engine has changed. Phones keep a copy of the app, so after an update close and reopen it (or refresh) to get the new version.

You can add the app to your home screen ("Add to Home Screen" in Safari, "Install app" in Chrome) and it opens full-screen like a normal app.

## The pages

| Page | For | What it does |
| --- | --- | --- |
| `index.html` | The storyteller | The grimoire, night order, night helper and everything else. |
| `player.html` | Players | Join a live game with the game code and see your character and night info. |
| `sheet.html` | Anyone | The character sheet for the current script. |

---

## Quick start

1. **Setup → Choose a script**: choose a script (Trouble Brewing is the easiest to learn on).
2. **Setup → Choose the characters**: set the number of players, tick the characters, and fix anything the setup check flags ("Choose for me" or "Do this for me" does it for you).
3. **Let players draw** (each player taps a number and sees their token) or **Add all myself** (put everyone straight on the grimoire, then show each player their character: tap their token, then **Show to player**).
4. On the grimoire, tap each token and give it the player's name. Drag tokens to where people sit, then tap **Arrange**.
5. Tap **Check**. Red means something's wrong, yellow means the bluffs or a first night reminder are missing, green means you're ready. (You can start on yellow: the app chooses the rest.)
6. Tap **Begin the first night**, then **Next** in the bar. Do what each card says and tap **Next** again.
7. In the day, tap a player and **Mark as dead** when they're executed. Or tap **The day** to write down nominations, votes and what players do. Then tap **Start the night**.
8. When a team wins, the app tells you. **Menu → End game & reveal** gives you a reveal script and a summary to share.

New to storytelling? Turn on **Setup → New storyteller guide**. It walks you through all of this on screen, one step at a time.

---

## How to use the app

### The layout

The grimoire is the main screen, and you can run the whole game from it. Every screen has the same bar at the bottom. Its **Menu** holds the grimoire tools and the other screens:

- **Grimoire**: the circle of tokens.
- **Setup**: the script, the characters, players, players' phones and the guide.
- **Night Order**: the whole night order, to read or to step through.
- **Info Tokens**: cards to show players ("This is the Demon", "You are", and your own).
- **More**: notes, jinxes, the character sheet and information about the app.

On the other screens, **Go to the grimoire** takes you back, and the script's name is at the top. When players' phones are connected, a small pill shows how many.

### Setup

**Choose a script.** Pick one of the three base scripts, or load a custom script: upload the JSON file, enter its URL, or paste it. Only load scripts from sources you trust.

**Choose the characters.**
- Set the number of players. The table shows the usual number of Townsfolk, Outsiders, Minions and Demons.
- Tick the characters. The box at the top checks the numbers and allows for characters that change the setup: the Baron, Godfather, Fang Gu, Vigormortis, Balloonist, Hermit, Kazali, Lil' Monsta, Summoner, Lord of Typhon, Xaan, Legion, the Atheist and the rest. Characters that need another one, like the Choirboy (the King) or the Huntsman (the Damsel), are flagged too.
- **Do this for me** swaps characters at random to fix the numbers. It leaves alone the characters you picked that change the setup.
- **Let players draw** lets players draw their tokens one at a time. **Add all myself** puts every character straight on the grimoire.

**The Drunk.** The Drunk's token shows both halves: the Drunk, and the Townsfolk they think they are. The app picks a Townsfolk that isn't in play and isn't a bluff, preferring one that learns things (so their false info matters). Change it from the token menu.

**Player list.** Type everyone's names, one per line, in seating order (clockwise). **Name the grimoire** writes them onto the tokens. The list is saved for next time.

**Players' phones** and **Join a game as a player**: see [Players' phones](#players-phones).

**New storyteller guide.** Turns the on-screen guide on or off.

### The grimoire

- **Tap a token** to open its menu. From there you can:
  - name the player;
  - add a reminder;
  - mark them as dead or bring them back to life and track their ghost vote;
  - turn the token upside down (alignment);
  - replace or remove the character;
  - show the player their character;
  - **hand them the phone** (see below);
  - change who the Drunk thinks they are.
- **Drag tokens** to move them. Their reminders go with them.
- **Reminders** sit along the line from each player towards the middle of the circle, so it's always clear whose they are. During the game the app puts them down and takes them away.
- By day, the middle of the circle says **how many votes** an execution needs.
- At night, a **gold ring** marks everyone who wakes, and the brightest is next. A tick means they've been. Tap a token with a ring to see just their turn.

**What you do on the grimoire is the record.** Mark somebody as dead, or put a reminder beside them ("Poisoned", "Protected"...), and the app works out what happened: the Demon's attack, the execution, the Poisoner's choice. It only asks when there's more than one possibility. You can also change a character, a side or a seat, or bring somebody back to life. Every change has an **Undo**.

**Hand them the phone.** Tap a player's token, then **Hand them the phone**, to let them choose players or characters themselves or look something up. They only see what they're allowed to see: at night, the circle doesn't show who else has died (or come back to life) since dusk.

The bar under the circle changes with the game:

| Button | When | What it does |
| --- | --- | --- |
| **Menu** | Always | All the tools (below) and the other screens. |
| **Arrange** | Setup | Spaces the tokens evenly around the circle, keeping their order. Reminders move with them. |
| **Check** | Setup | Checks the grimoire. Glows **red** when something needs fixing, **yellow** when bluffs or reminders are missing, and **green** when everything's set. |
| **Bluffs** | Setup | The Demon's three bluffs. |
| **Reminder** | In the game | Put any reminder on the grimoire. |
| **Tonight** | At night | Tonight's order. |
| The gold button | Always | The next step: **Begin the first night**, **Next**, **The day**... |

Before the game, **Check** lists:
- **Problems**: the wrong number of each character type, a Marionette not next to the Demon, characters that can't be in one game...
- **Quick fix**: swaps a character to fix the numbers;
- **Worth knowing**: anything else to keep in mind.

During the game it tells you who is **drunk, poisoned or without their ability** (and why), and who's **not what they seem**.

**Demon bluffs.** The app suggests three good characters that aren't in play, mixed the way experienced storytellers like:
1. an **information role that keeps learning** (hard to bluff because people test it, but town hesitates to execute it);
2. a role with **no information to give** (easy to bluff: Mayor, Slayer, Soldier, Ravenkeeper...);
3. a **first-night information role** (risky: town is quick to execute it, but if it's spared it's often trusted for the rest of the game).

**First night reminders.** The app suggests the Washerwoman's, Librarian's and Investigator's players, the red herring and the rest. You can pick them in the **Check**, or let the app do it as you step through the night, and you can always pick something else. The first night leans towards helping evil:

- a Spy or Recluse seems to be something they're not about **70%** of the time when they can be shown (the Chef's number: **80%**; the Librarian: see below), unless that would give the evil team away;
- the Librarian is seldom shown the Spy (**20%**): usually it's a real Outsider, or "none" if there isn't one;
- somebody drunk or poisoned is usually told something false about good players, a Minion now and then, and seldom the Demon: once the town finds out it was false, whoever it named is the first they look at;
- a Drunk who thinks they're the Fortune Teller gets a red herring as well, and is told "yes" about them;
- the Washerwoman gets the Spy before the Librarian does;
- nobody gets a second reminder while somebody else would do. That includes the "Wrong" reminders and the red herring, and the app keeps a player free if a character who wakes later has nobody else to point at;
- the "Wrong" reminders usually go on good players (a Minion about 15% of the time, the Demon about 5%, so nobody can be sure).

### Grimoire tools

Tap **Menu** for:

| Tool | What it does |
| --- | --- |
| **Reminder** | Put any reminder on the grimoire. |
| **Bluffs** | The Demon's three bluffs. |
| **Check** / **Arrange** | As in the bar. |
| **Padlock** (corner of the grimoire) | Locks the characters so they can't be moved by accident. Reminders still move. |
| **Undo** | Takes the last thing back. |
| **The day** | Nominations, votes, the execution, and everything players say and do by day. See [The day](#the-day). |
| **Game so far** | The night-by-night story of the game so far. See [Game so far](#game-so-far). |
| **End game & reveal** | Finish the game: who won, a reveal script and a summary to share. |
| **Add token** | Add a character token. |
| **Save / Load** | Save the whole game to a file or text, or load one. |
| **Add traveller** / **Add fabled** | Add a Traveller or a Fabled (or Loric) to the game. |
| **Show tokens** | Show a player a character token full-screen. |
| **Token Settings** | Token size and display options. |
| **Puzzles** | Logic puzzles for between games. See [Puzzles](#puzzles). |
| **Clear Grimoire** | Start again (asks first). |

### The night order and the night helper

**Night Order** lists the characters in play in the order they wake. The tabs switch between the **First night** and **Other nights**, and switch by themselves as the game goes on. Tap a character to read about them. The red rows are the evil team's setup (**Minion info** and **Demon info**).

The night order is a guide: use as much of it as you like. Tap **Next** in the grimoire's bar (or **Step through the night** here) to open the **night helper**. It only stops at characters who have something to do tonight: the Ravenkeeper only on the night they die, the Undertaker only after an execution. For each one it shows:

1. **Who**: the player to wake.
2. **Their choice**: if they choose a player or a character, pick it from the menu, or tap **Hand them the phone** and let them choose. The menus only offer what the rules allow.
3. **What to tell them**, if they learn something.
4. **Show to player**: shows it as a card you can turn round to the player.

Tap **Next** and the app does the rest: who dies, who's saved, who's poisoned now, who becomes the Demon. If somebody has to be told something, or there's something for you to decide, that's the next card. **Previous** takes the last step back, as many times as you like.

After the last character, the helper tells you who died in the night, and the day begins.

The night helper knows the rules for:

- every character in **Trouble Brewing**, **Bad Moon Rising** and **Sects & Violets**;
- all the **experimental** characters;
- the **Travellers**, and the **Fabled and Loric** that change what happens at night or when somebody dies;

including how they affect each other. For example: the Spy and Recluse registering as something else, the Vortox, the No Dashii's poison, the Lycanthrope's Faux Paw, Legion registering as a Minion, the Magician in the evil team's info, the Poppy Grower, the Marionette, the Lil' Monsta babysitter, and the Hermit having every Outsider ability on the script.

### Answers: truth, tricks and lies

Each answer is labelled:

- **Truth**: the true answer.
- **Trick**: a legal answer because someone **registers** as something else (the Spy as good, the Recluse as evil, a red herring as the Demon...).
- **Lie**: a false answer, allowed because the player is **drunk or poisoned** (or the Vortox is in play, or they're the Drunk).

The app only offers false information when an ability allows it. When there's a real choice, the card says **"You choose"** and lists the options. The app's pick is marked **★**. To find it, the app imagines hundreds of games the town could think are going on, given what everybody would claim to be, and checks with the rules how much suspicion each answer would put on the real evil team, and whether anybody would believe it. That works the same way for every character. Tap another option if you prefer: you see a few good ones of each sort, and **more…** shows all of them.

You always have the last word. The small **Tell them something else…** link at the bottom lets you give any answer you like, also when the app says there's only one. If it goes against the rules as the app understands them, the card warns you, and then lets you. It's recorded as your choice.

### The day

Tap **The day** in the grimoire's bar (or **Menu → The day**). You don't have to: marking the executed player as dead on the grimoire is enough. There you record what happens, as much or as little as you like:

- **Nominations and the execution.** Write down who nominated whom and who voted, and the app keeps count and says who's about to die. Or just say who was executed.
- **What players say and do.** The Slayer's shot, a guess at the Damsel, the Gossip's statement, the Travellers who act by day... Only what's possible in this game is offered, also to somebody who has another character's ability.
- **Up to you.** What the storyteller decides, such as somebody who broke their madness.

The app works out what comes of it, and asks when it's your decision. For example, when the Slayer shoots the Recluse, it asks whether the Recluse registers as the Demon. **Undo** takes the last thing back. When the day is over, tap **Start the night**.

### Deaths

Most deaths happen by themselves: at night from the helper, by day from **The day**. You can also tap a player's token, then **Mark as dead**, and the app records how they must have died. If it could have been more than one thing, it asks **how they died**; you can also say it's only to put a mistake right (then nothing comes of it). A Traveller is exiled.

The app handles what follows: who's protected, who becomes the Demon, whose ability starts or ends, and whether the game is over.

### Game so far

**Menu → Game so far** shows the story of the game up to now, night by night and day by day. You'll see the evil team and the bluffs, who learned what (and whether it was true, a trick or a lie), who was poisoned or protected, who died and how. It opens at the latest night. It builds up as you step through the nights and record the days. It's the same story the end-of-game summary tells.

### Ending the game

When a team wins, the app says so (for example "Evil wins! Ann, the Saint, was executed: their team loses.") and offers to end the game. **Menu → End game & reveal** lets you confirm the winner, then gives you:

- a **story** to read out as you reveal the grimoire: up to four short passages about what really went on (who was fooled and what it cost, a shot that should have won, a kill the Monk stopped...), then how the game was decided. Leave out any you don't like, or add one from **more you could tell**;
- **who was who**, and who changed character;
- a **summary picture** to share, and the same summary as text.

### Players' phones

Players can follow the game on their own phones. This is optional: everything works without it.

1. **Setup → Players' phones**. Choose **Keep a record** (players keep their character and a list of what they learned each night) or **Disappearing** (everything shows for a few seconds, then disappears), then tap **Start**. You get a game code.
2. Players open `player.html` (or **Setup → Join a game as a player**) and enter the code.
3. Their names appear on your side. Match each phone to a seat.
4. Send each player their character. In the night helper, **Show to player** also sends the card to that player's phone.

Everyone needs an internet connection. Messages travel through free public relays (EMQX and HiveMQ) and are encrypted on the phones, so the relays only see gibberish. Each player can only read their own. If a phone drops out, it catches up when it reconnects. The pill at the top shows who's connected and up to date.

### Info tokens, notes and jinxes

- **Info Tokens**: full-screen cards to show players, like "This is the Demon", "These are your Minions" and "You are". Add your own with **Add info token**.
- **Notes** (under More): a notepad for the game, saved on this device.
- **Jinxes** (under More): the official jinxes between the characters on your script.
- **Character sheet** (**Setup → Character sheet**, or `sheet.html`): the current script's sheet, with a QR code so players can open it on their own phones.

### Saving and moving a game

The game is saved on your device as you go, so closing the app or refreshing is safe. **Menu → Save / Load** saves everything to a file or text: the game so far, the grimoire, bluffs, notes and connected phones. Load it on another device to carry on there.

### Custom scripts and experimental characters

Load a custom script from **Setup → Choose a script**. All 181 official characters work, including the experimental ones:

- **Tokens and images:** every character has its official token image, night order position, reminders and jinxes.
- **Setup counts** are read from each character's setup text ("[+2 Outsiders]", "[-1 or +1 Outsider]", "[+1 Minion]", "[No Demon]", "[+the King]"...). Homebrew characters written the same way work too.
- **Night steps:** every character that wakes has one in the night helper, following the same rules. Defaults favour evil believably, and false info is only offered when an ability allows it.
- **Homebrew characters:** the app can't know their rules. They're woken in their place in the night order, with their reminder text, and the rest is up to you.

### Running a game your own way

The app follows the rules, but it's your game:

- you can change characters, sides, deaths and seats on the grimoire at any time, and the game follows;
- the night order works as a plain list without opening the helper;
- who dies, who's drunk and what false information to give is yours to pick wherever the rules leave it to the storyteller;
- everything can be undone, one step at a time.

### Puzzles

**Menu → Puzzles** has logic puzzles: a game is nearly over, and from what everybody says you work out who's the Demon and who's the Minion. They don't touch the game on your grimoire.

- Tap **The Imp**, **The Minion** or **Good**, then tap a player to mark them. **Check** tells you if you're right, and **Hint** gives away a good player.
- Every puzzle has **exactly one answer**: the app has tried every other evil team, with the real rules.
- **Why not?** shows the few clues that can't all be true if it's who you say. When you've solved it, move the Imp or the Minion to see why it couldn't be anybody else.
- They can come **from any script**: Trouble Brewing, Bad Moon Rising, Sects & Violets, or whichever script you last loaded in the app. Characters whose ability depends on the storyteller's judgement, on votes or on players' own words are left out; the page says who, and why.
- The app comes with 90 puzzles, 30 for each of the three scripts above, easy to hard. It also makes its own, as many as you like, for 5 to 8 players. That can take a while on an older phone, and longer for scripts where a lot can happen at night.

---

## Tips

- **Name the players.** Every instruction then reads "Point to Ann and Bo" instead of "Seat 3 and Seat 7".
- **Use Arrange and the padlock** once everyone's seated, so you don't knock tokens out of place mid-game.
- **Do the Check before the first night.** Green means the setup is right.
- **Use "Game so far"** whenever you lose track. It's also good for checking what a player was told on an earlier night.
- **For the Spy**, show them your phone on the grimoire itself.

---

## Building from source

The source is a Symfony/Twig app with Webpack Encore. The static build renders every page to plain HTML for GitHub Pages:

```sh
yarn install
yarn build:pages      # writes the site to dist-pages/ (works on Windows too)
yarn test             # checks the characters' rules (needs Node 22.7 or later)
```

Upload the contents of `dist-pages/` (plus `LICENSE` and this `README.md`) to your Pages repository.

The interesting parts:

| Path | What's there |
| --- | --- |
| `assets/js/core/` | The rules engine. It knows nothing about the page. A game is a list of facts (who's who, what they chose, who died); everything else is worked out from them, so an undo is one fact fewer. |
| `assets/js/core/characters/` | Every character's rules, by edition. Each character has one entry that says what's special about it. |
| `assets/js/core/rules.js` | The questions everything asks: who has an ability, whether it works, who registers as what, who may choose whom, who acts tonight. |
| `assets/js/core/game.js` | What can happen in a game: turns, deaths, votes, executions, changes of character, the end. |
| `assets/js/table/` | Between the rules and the page: starting a game from the grimoire (`setup.js`), the check (`check.js`), the steps of the night (`night.js`), the forms of the day (`day.js`), what a player is told (`answers.js`), the wording (`words.js`), and keeping the grimoire and the game the same (`board.js`). |
| `assets/js/processes/` | The screens: `night-screen.js`, `day-screen.js`, `grimoire-tools.js`, `end-game.js`, `guide.js`... |
| `assets/js/night/highlights.js` | The night-by-night account of the game and the summary. |
| `assets/js/night/story.js` | The few sentences to read out at the reveal. Add a new kind in `findBeats`. |
| `assets/js/night/setup-rules.js` | Setup counts read from each character's setup text. |
| `assets/js/live/` | Players' phones (encrypted, over public relays). |
| `assets/js/puzzles/` | The logic puzzles: making them (`make.js`), solving them with the rules engine (`solve.js`), and why a wrong guess is wrong (`why.js`). `tools/puzzles/` writes the ready-made set, and has a second solver that doesn't use the engine, to check the first. |
| `assets/static/data/en_GB.js` | Character data (from the official release). |
| `tests/core/` | Tests for the rules, character by character, and whole games played by themselves. If you change a character, add a case here. |

## Credits

- **[Pocket Grimoire](https://github.com/Skateside/pocket-grimoire)** by Skateside: the original app this is built on ([pocketgrimoire.co.uk](https://www.pocketgrimoire.co.uk)).
- [canahaic/pocket-grimoire](https://github.com/canahaic/pocket-grimoire): the fork this build started from.
- **Blood on the Clocktower** by Steven Medway and The Pandemonium Institute. Character names, abilities and images are theirs, used under the [Community Created Content Policy](https://bloodontheclocktower.com/pages/community-created-content-policy). Rules questions: the [official wiki](https://wiki.bloodontheclocktower.com).

Unofficial and fan-made. Not affiliated with or endorsed by The Pandemonium Institute.
