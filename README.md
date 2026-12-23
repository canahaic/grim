# Pocket Grimoire (personal build)

A phone-friendly storyteller's grimoire for *Blood on the Clocktower*, made to run as a static site on GitHub Pages.

This is a modified build of **[Pocket Grimoire](https://github.com/Skateside/pocket-grimoire)** by Skateside ([pocketgrimoire.co.uk](https://www.pocketgrimoire.co.uk)), forked from [canahaic/pocket-grimoire](https://github.com/canahaic/pocket-grimoire). All credit for the original app goes to its authors. This build adds:

- a **night helper** that steps through each night and works out what every character learns;
- **checks** for the setup and the grimoire, with one-tap fixes;
- rules logic for **every official character**, including the experimental ones, so custom scripts work;
- a **game log**, a **"Game so far"** view and an **end-of-game summary** you can share;
- **players' phones**: players join with a code and receive their character and night info;
- a **new storyteller guide** that walks you through your first game.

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
- [Tips](#tips)
- [Building from source](#building-from-source)
- [Credits](#credits)

---

## Publishing the site

1. Put everything from the site package (`index.html`, `build/`, `player.html` and the rest) at the root of a GitHub repository.
2. In the repository: **Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`**.
3. After a minute or two the app is at `https://<your-name>.github.io/<repository>/`.

The official character icons come with the site (`build/img/roles/`, one per character), so it doesn't need the wiki to show them and works with a poor connection. GitHub's web uploader takes 100 files at a time, so the site package comes in batches: upload each one into the repository root.

To update, upload the new files over the old ones. Phones keep a copy of the app, so after an update close and reopen it (or refresh) to get the new version.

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
4. On the **Grimoire**, tap each token and give it the player's name. Drag tokens to where people sit, then tap **Arrange**.
5. Tap **Check**. Use **Pick the Demon bluffs**, then **Place the first night reminders**. When Check glows green you're ready.
6. **Night Order → Step through the night**. Do what each card says and tap **Next**.
7. In the day, tap a token and **Mark as dead** to execute someone. Each night, step through the night again.
8. When a team wins, the app tells you. **Tools → End game & reveal** gives you a reveal script and a summary to share.

New to storytelling? Turn on **Setup → New storyteller guide**. It walks you through all of this on screen, one step at a time.

---

## How to use the app

### The layout

The bar at the bottom switches between the main screens:

- **Setup**: the script, the characters, players, players' phones and the guide.
- **Grimoire**: the circle of tokens and the grimoire tools.
- **Night Order**: tonight's order and the night helper.
- **Info Tokens**: cards to show players ("This is the Demon", "You are", and your own).
- **More**: notes, jinxes, the character sheet and information about the app.

The script's name is shown at the top. When players' phones are connected, a small pill there shows how many.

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
  - show the token to the player;
  - change who the Drunk thinks they are.
- **Drag tokens** to move them. Their reminders go with them.
- **Reminders** sit along the line from each player towards the middle of the circle, so it's always clear whose they are.
- The corner shows **how many votes** an execution needs today.

The toolbar under the circle:

| Button | What it does |
| --- | --- |
| **Arrange** | Spaces the tokens evenly around a circle, keeping their order. Reminders move with them. |
| **Check** | Checks the grimoire. Glows **red** when something needs fixing and **green** when everything's set. |
| **Bluffs** | The Demon's three bluffs. |
| **Anchor** | Locks the tokens so they can't be moved by accident. |
| **Tools** | The rest of the tools (below). |

**Check** lists:
- **Problems**: the wrong number of each character type, missing reminders, the Demon with no bluffs, a Marionette not next to the Demon...
- **Quick fixes**: swap a character to fix the numbers, **Pick the Demon bluffs**, **Place the first night reminders**. Do the bluffs first: a Spy may pose as one of them.
- **Your choices**: who can register as something else (the Spy, Recluse, Hermit, Legion...) and which characters that affects.
- **Worth knowing**: anything else to keep in mind.

**Demon bluffs.** The app suggests three good characters that aren't in play, mixed the way experienced storytellers like:
1. an **information role that keeps learning** (hard to bluff because people test it, but town hesitates to execute it);
2. a role with **no information to give** (easy to bluff: Mayor, Slayer, Soldier, Ravenkeeper...);
3. a **first-night information role** (risky: town is quick to execute it, but if it's spared it's often trusted for the rest of the game).

**First night reminders.** The app places the Washerwoman's, Librarian's and Investigator's reminders, the red herring and the rest, by players that fit the rules. Where there's a choice, it picks what helps evil believably. For example, the "Wrong" reminders usually go on good players (a Minion about 15% of the time, the Demon about 5%, so nobody can be sure), and the Fortune Teller's red herring on a Townsfolk. The Spy and the Recluse are favourites, but once they have a reminder the app usually picks someone else, so the information is spread around.

### Grimoire tools

Tap **Tools** for:

| Tool | What it does |
| --- | --- |
| **Add reminder** | Put any reminder on the grimoire. |
| **Day events** | Record what happens by day: a Slayer shot, a Virgin nomination, the Witch's curse, the Golem's nomination, a guess at the Damsel... The app works out what happens. |
| **Game so far** | The night-by-night story of the game so far. See [Game so far](#game-so-far). |
| **End game & reveal** | Finish the game: who won, a reveal script and a summary to share. |
| **Add token** | Add a character token. |
| **Save / Load** | Save the whole game to a file or text, or load one. |
| **Add traveller** / **Add fabled** | Add a Traveller or a Fabled (or Loric) to the game. |
| **Show tokens** | Show a player a character token full-screen. |
| **Token Settings** | Token size and display options. |
| **Clear Grimoire** | Start again (asks first). |

### The night order and the night helper

**Night Order** lists tonight's characters in order. Use **−/+** to change the night number: night 0 is the first night. The tabs switch between the **First night** and **Other nights**, and switch by themselves as the game goes on.

- Rows only show the characters in play, and only the nights they actually have something to do. For example, the Ravenkeeper appears only on the night they die, and the Undertaker only after an execution.
- Each row shows a one-line summary of this game's answer. A tick means you've already done it tonight.
- The red rows are the evil team's setup (**Minion Info** and **Demon Info**).

Tap **Step through the night** (or any row) to open the **night helper**. For each character it shows:

1. **Who**: the player, with any reminders on them (Poisoned, Drunk...). Where two players hold the character (the Hermit, a promoted Minion...), a menu lets you pick.
2. **Their choice**: if they choose a player or a character, record it. Then **Show their choice** shows it back to them so they can confirm before you answer.
3. **The answer**: what to tell them, with a short how-to ("Show 1 finger", "Show the Chef token and point to Ann and Bo").
4. **Show to player**: shows the answer as a card you can turn round to the player.
5. **Notes and buttons**: things to remember, and one-tap changes to the grimoire.

When you record a choice, the obvious grimoire change happens by itself, with an **Undo**: the Poisoner's reminder moves, the Demon's target is marked dead, the Monk's protection goes on. If something protects the target, nobody dies: the card says why, and a button kills them "anyway" if you disagree. When a character changes (the Pit-Hag, the Barber, the Snake Charmer, the Fang Gu...), the tokens are swapped with the right alignments and you get a "You are now the..." card for each player it happened to. Changes that are your decision stay buttons you tap yourself.

The night helper knows the rules for:

- every character in **Trouble Brewing**, **Bad Moon Rising** and **Sects & Violets**;
- all the **experimental** characters;
- the **Travellers**, and the **Fabled and Loric** that change what happens at night or when somebody dies;

including how they affect each other. For example: the Spy and Recluse registering as something else, the Vortox, the No Dashii's poison, the Lycanthrope's Faux Paw, Legion registering as a Minion, the Magician in the evil team's info, the Poppy Grower, the Marionette, the Lil' Monsta babysitter, and the Hermit having every Outsider ability on the script.

When you reach the end of the night, the helper closes and the app moves to the day. If someone who must choose a player has nothing recorded, it tells you first (tap **Finish night** again to go on anyway).

### Answers: truth, tricks and lies

Each answer is labelled:

- **Truth**: the true answer.
- **Trick**: a legal answer because someone **registers** as something else (the Spy as good, the Recluse as evil, a red herring as the Demon...).
- **Lie**: a false answer, allowed because the player is **drunk or poisoned** (or the Vortox is in play, or they're the Drunk).

The app only offers false information when an ability or effect allows it. When there's a real choice, the card says **"You choose"** and lists the options. The app's pick is marked **★**. It's the one that helps evil without being obvious: a believable lie, or a trick that muddies things for the good team. Tap another option if you prefer.

The **…** button lets you set any answer at all. If it's outside the rules the app knows, it says so but doesn't stop you.

If you change something that was set up on the first night, like the Washerwoman's two players or the red herring, the app warns you and offers to move the reminders to match. Changing a drunk or poisoned player's answer is just misinformation and doesn't change the setup.

### The day

The grimoire shows how many votes an execution needs. Record day abilities in **Tools → Day events**: the Slayer's shot, a nomination of the Virgin, the Witch's curse, and (when they're in play) the Golem, Psychopath, Goblin, Damsel, Puzzlemaster, Alsaahir, Fisherman, Cult Leader, Mezepheles, Harpy, Riot and Atheist, the Travellers who act by day (the Gunslinger, Judge, Gangster, Gnome...), and the Duchess, Doomsayer, Fiddler, Ferryman and Ventriloquist. Somebody with another character's ability (the Philosopher, Alchemist, Hermit...) is offered it too. The app asks about anything that could change the result. For example, when the Slayer shoots the Recluse, it asks whether the Recluse registers as the Demon.

### Deaths

Mark a player as dead (tap their token, then **Mark as dead**) and the app asks **how they died**: executed, at night, or other (a Traveller is exiled). Then it handles what follows:

- **Protection:** the Fool, Sailor, Tea Lady, Devil's Advocate, Pacifist, Vizier, Scapegoat and Storm Catcher.
- **Win conditions:** the Saint, Evil Twin, Mastermind, Klutz, Leviathan, Atheist and Goblin; the last Demon dying; two players left.
- **Promotions:** the Scarlet Woman becoming the Demon, and the Imp's star-pass.
- **What happens next:** the Undertaker's reminder, the Minstrel, the Sweetheart, Barber, Moonchild, Grandmother, Godfather and Zombuul, the Pixie gaining an ability, the Lleech's host, the Cannibal's lunch, the Hatter's tea party, the Farmer, Banshee and Plague Doctor.

Each step has an Undo. **Oops - they're not dead** undoes the whole death.

### Game so far

**Tools → Game so far** shows the story of the game up to now, night by night and day by day. You'll see the evil team and the bluffs, who learned what (and whether it was true, a trick or a lie), who was poisoned or protected, who died and how. It opens at the latest night. It builds up as you use the night helper, mark deaths and record day events. It's the same story the end-of-game summary tells.

### Ending the game

When a team wins, the app says so (for example "Evil wins! Ann, the Saint, was executed: their team loses.") and offers to end the game. **Tools → End game & reveal** lets you confirm the winner, then gives you:

- a **story** to read out as you reveal the grimoire: up to four short passages about what really went on (who was fooled and what it cost, a shot that should have won, a kill the Monk stopped...), then how the game was decided. Leave out any you don't like, or add one from **more you could tell**. Star something in the night helper to be sure it's included;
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

The game is saved on your device as you go, so closing the app or refreshing is safe. **Tools → Save / Load** saves everything to a file or text: the grimoire, reminders, bluffs, notes, night number and connected phones. Load it on another device to carry on there.

### Custom scripts and experimental characters

Load a custom script from **Setup → Choose a script**. All 181 official characters work, including the experimental ones:

- **Tokens and images:** every character has its official token image, night order position, reminders and jinxes.
- **Setup counts** are read from each character's setup text ("[+2 Outsiders]", "[-1 or +1 Outsider]", "[+1 Minion]", "[No Demon]", "[+the King]"...). Homebrew characters written the same way work too.
- **Night steps:** every character that wakes has one in the night helper, following the same rules. Defaults favour evil believably, and false info is only offered when an ability allows it.
- **Homebrew characters:** the app can't know their rules. Their night step shows their reminder text and lets you record whatever they learn.

Some day-only abilities (the Alsaahir, Fisherman, Zealot, Politician, the Puzzlemaster's guess, Gangster, Gnome...) aren't automated. Run them from the rules text.

### Running a game your own way

The app suggests and helps, but it never forces anything:

- you can move tokens, place reminders, shroud players and flip alignment by hand at any time;
- the night order works as a plain list without opening the helper;
- the **…** button sets any answer;
- checks and death prompts are advice, and everything the app changes has an **Undo**.

---

## Tips

- **Name the players.** Every instruction then reads "Point to Ann and Bo" instead of "Seat 3 and Seat 7".
- **Use Arrange and Anchor** once everyone's seated, so you don't knock tokens out of place mid-game.
- **Do the Check before the first night.** Green means the setup, reminders and bluffs are all done.
- **Use "Show their choice"** for anyone who chooses something (the Fortune Teller, Dreamer, Gambler...). It saves arguments later.
- **Use "Game so far"** whenever you lose track. It's also good for checking what a player was told on an earlier night.
- **For the Spy**, hand them your phone on the Grimoire tab.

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
| `assets/js/night/roles.js` | The base-edition characters. Each character's entry holds everything about it: its night step, when it wakes, what happens when someone dies, how it can end the game, and how the summary tells it. |
| `assets/js/night/roles-extra.js` | The same for the experimental characters, Travellers and Fabled. |
| `assets/js/night/turns.js` | Who acts tonight: the one rule that the night order, the night helper and the Chambermaid all ask. It follows from the grimoire and the log, so a character changing hands needs no code of its own. A character that's different says so in its entry in `roles.js` (`wakes`, `actsTonight`, `wakesWhenDead`). |
| `assets/js/night/winner.js` | Who has won, and why. The grimoire, the death window, the night helper and the end of the game all ask here. A character that changes the answer says so in its entry (`decidesWin`, `blocksWin`, `flipsWin`...). |
| `assets/js/night/dying.js` | What a death sets off: who's saved, what else happens, who replaces the Demon. It runs each character's `death` rules in order; the death window only shows the result. |
| `assets/js/night/answers.js` | What a player is told: picks the truth, a legal trick or a lie, and checks that every answer is one the rules allow. |
| `assets/js/night/state.js` | The grimoire as the rules see it. To ask who has an ability, use `state.working(id)` (it works), `state.having(id)` (they have it) or `state.holderOf(id)` (one of them): they include anyone who borrowed it. |
| `assets/js/night/when.js` | Shared questions about the game so far (who died today, once-per-game abilities used...). |
| `assets/js/night/state.js` | Reads the grimoire: who's who, registration, drunkenness and poison. |
| `assets/js/night/effects.js` | Who is drunk or poisoned and why, worked out from the characters in play and the reminders. An effect ends when whoever caused it dies, or is drunk or poisoned. It also holds the rule that a drunk or poisoned player's ability does nothing to the grimoire (characters only mark the exceptions, like a once-per-game ability being used up). |
| `assets/js/night/log.js` | The game log. Deaths and the end of each day keep who was drunk or poisoned at that moment, so wins are judged as things were then. |
| `assets/js/night/setup-rules.js` | Setup counts read from each character's setup text. |
| `assets/js/night/checks.js` | The grimoire check. |
| `assets/js/night/highlights.js` | The night-by-night account of the game and the summary. |
| `assets/js/night/story.js` | The few sentences to read out at the reveal. Add a new kind in `findBeats`. |
| `assets/js/processes/night-helper.js` | The night helper. |
| `tests/` | Tests for the rules: who dies, who's protected, who learns what, who wins. They run the real rules on a pretend grimoire. If you change a character, add a case here. `tests/guards.test.mjs` reads the code and fails if one of these shared questions is answered somewhere else again. |
| `assets/js/processes/deaths.js` | What happens when someone dies. |
| `assets/js/live/` | Players' phones (encrypted, over public relays). |
| `assets/static/data/en_GB.js` | Character data (from the official release). |

## Credits

- **[Pocket Grimoire](https://github.com/Skateside/pocket-grimoire)** by Skateside: the original app this is built on ([pocketgrimoire.co.uk](https://www.pocketgrimoire.co.uk)).
- [canahaic/pocket-grimoire](https://github.com/canahaic/pocket-grimoire): the fork this build started from.
- **Blood on the Clocktower** by Steven Medway and The Pandemonium Institute. Character names, abilities and images are theirs, used under the [Community Created Content Policy](https://bloodontheclocktower.com/pages/community-created-content-policy). Rules questions: the [official wiki](https://wiki.bloodontheclocktower.com).

Unofficial and fan-made. Not affiliated with or endorsed by The Pandemonium Institute.
