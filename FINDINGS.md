# What else is in the Claude app

[На русском](FINDINGS.ru.md)

The games are a small part of the app. This is the rest of what turned up in Claude 20.3155.1.0 for Windows on 27 December 2026. It comes from the installed app's files, its log, and what Claude can do on our account.

- ✅ we have it
- 🔍 it's in the code, not checked on our side
- ⛔ switched off for us

## What you can do with it

- **Ask Claude to make a mod.** Change Claude's colors, add a panel next to the chat or a command of your own.
- **Build the desk pet.** You need an M5StickC Plus board. Anthropic provides the firmware.
- **Model a part and print it.** 3D Builds exports STL and 3MF.
- **Take a scene out of the app and run it on its own.** That's how the games here were made. A module of the site is an address, a list of what it needs and one function. The page supplies what's missing and starts it. `snow/index.html` has a working loader.
- **Show the screen-theme worlds in a browser.** They are written in GLSL for WebGL2, which browsers understand. There is no page for them yet.
- **Turn on what's useful to you.** The morning brief, a phone widget, an artifact as a Windows app.

## The big ones

- ⛔ **Screen themes.** Claude redraws the whole computer screen, the desktop and every app's windows included. Ask it to "make my computer look like an old handheld console" and it comes up with a theme. There are materials (oil, watercolour, stained glass, wool, blueprint, neon, hologram) and 102 ready-made 3D worlds, listed at the end, which take up 12 MB of code. To redraw the screen, the app records it. Marked for the next version.
- ✅ **Mods.** Claude's interface can be changed: colors, panels next to the chat, the status line, your own commands, reactions to what Claude does. A theme can have sound too: the app synthesizes the background and the "sent", "done" and "error" cues.
- ✅ **Desk pet.** An ESP32 device that shows over Bluetooth what Claude is up to and lets you approve or deny an action with a button. Anthropic has [published an example](https://github.com/anthropics/claude-desktop-buddy). According to the log, the app starts the link for it at every launch. Menu: Help → Troubleshooting → Enable Developer Mode, then Developer → Open Hardware Buddy.
- ✅ **3D Builds.** Claude models parts, stress tests them and gives you STEP, STL and 3MF files for printing, a build plan and a parts list. It opens existing models too.
- 🔍 **Claude Duet.** A separate app: one ongoing chat in which Claude checks in with you during the day.

## Jokes and small things

- 🔍 **"Zoom In (indie cooler version)".** A hidden menu item. You can't see it, but it's what makes `Ctrl` and `=` zoom in.
- 🔍 **"Hello, night owl".** The app's greeting from 22:00 to 5:00.
- 🔍 **Holiday greetings.** "Snow day?", "Let it snow" and "Fireside chat?" appear at set hours from 22 to 30 December. "Fireside chat?" shows up only on the 26th and the 28th, from 22:00 to midnight.
- ✅ **Four Clawd animations:** at a laptop, walking sideways, snoozing, stretching.
- ✅ **Code names.** The snow is meandering orbit, screen themes are opal newt, computer use is chicago, the Code tab is epitaxy.

## Easy to miss

- 🔍 **Keys.** `Ctrl+K` command palette, `Ctrl+/` list of shortcuts, `Ctrl+Shift+T` reopen a closed session, `Ctrl+Alt+Shift+N` new Code window, `Ctrl+Alt+Space` quick entry from any app.
- 🔍 **Windows.** The Window menu has "Keep on Top" and "Name and Color…", to label and tint a window.
- 🔍 **Selecting text from the keyboard.** The item "Select Text with the Keyboard".
- 🔍 **Commands.** `/insights` makes a report on your sessions, `/color` changes the glow of the message box.
- 🔍 **A dyslexia-friendly font** in the chat settings.
- ✅ **Morning brief.** Claude gets it ready for the start of your day. Run it with `/morning`.
- ✅ **Phone widgets.** Claude makes a home screen widget for Android or iPhone. In beta.
- ✅ **An artifact as an app.** Install it on Windows and it gets a tray icon, keyboard shortcuts and a window that floats over others.

## What Claude can do by hand

- ✅ **Work in windows without getting in your way.** It clicks and types in an app without bringing it to the front.
- ✅ **Record a GIF** of what it does in Chrome.
- 🔍 **Learn from a recording.** "Record a skill" records your screen and actions and turns them into a skill.
- 🔍 **Test phone apps.** It starts the Android emulator, taps, reads the log and takes screenshots. On a Mac it does the same with the iPhone simulator.
- 🔍 **Sign in to websites through a password manager** without seeing the passwords.
- 🔍 **Write code instead of taking single steps.** In the experimental Code Mode, Claude writes a program that calls its tools.
- 🔍 **Pick the model itself.** The Auto option chooses one to fit the task.

## What's inside

- ✅ A Linux virtual machine for Cowork tasks. Its memory, processors and disk can be set.
- ✅ Skills for Word, Excel, PowerPoint, PDF, front-end work and design systems.
- ✅ Ready-made servers for GitHub and Microsoft 365.
- ✅ Libraries for artifacts: charts, diagrams, 3D graphics, maps of the world and the US.
- ✅ 13 voice mode sounds.
- ✅ 242 settings for company administrators. Some are just called "reserved", with no explanation.
- ✅ The site's texts in ten languages besides English. Russian isn't one of them.
- ✅ An Anthropic module against fraud and abuse. Only its existence is noted here. How it works was deliberately not looked into.

## The 102 worlds of screen themes

- **Cities and streets (13):** a canal town, a harbour with a lighthouse, a white town on a cliff, an old seaside fair, a desert motel, a neon lane in the rain, a 1940s street under a railway in two versions, evening rooftops, a subway station, an autumn park, a village at Christmas, a Christmas market.
- **Nature and travel (14):** a forest of glowing mushrooms, a desert oasis, a tropical beach, a red canyon, an alpine lake, a coral reef, a volcano, the edge of a lava flow, jungle ruins, a camp under the Milky Way, a tea garden, airships over the clouds, a steam train in the snow, a castle on a crag.
- **Rooms and halls (18):** a cabin with a fire, a snow globe on a sill, a jade hall, a stone hall with stained glass, an old library, a greenhouse, a 1950s diner, a bakery, a farm kitchen, flooded pool rooms, a marble terrace from a 1990s dream, a theatre stage, a 1970s lounge, a jazz cellar, a party room, a wizard's study, a study on a rainy night, a smith's back room.
- **Workshops and machines (14):** a smithy, a maker's wall, a workshop behind a clock face, a garage with a racing car, a watch movement close up, a riveted steel hull, a circuit board as a city, a wall of instruments, a 1960s radar room, a jet cockpit, a synth studio, a data centre, an arcade, an office.
- **Old electronics (8):** a tube monitor, a 1990s desk, see-through colored cases, 1990s computer graphics, a terminal room, a 1980s home computer, a hacker's den, a 1970s wall unit with tape decks.
- **Made of something (23):** eight in modelling clay (an animator's bench, a harbour, a kitchen, another planet, a reef, a pond, a village, a dinosaur valley), a town of toy bricks, a knitted winter slope, a paper forest, a gingerbread village, a felt village, a farm on a quilt, a wooden harbour, a wooden railway, carved jade, marble and gold, rainbow glass, glass paperweights, glossy liquid, mosaic and carved stone, a dragon's hoard.
- **Like in the movies (5):** a desert epic, a haunted house, a symmetrical seaside hotel, a 1980s suburb at night with a string of lights, a candy-colored 1950s pool.
- **The future (7):** a road to a striped sun, a starship bridge, a colony on Mars, a flat in a tower, a noodle bar, a night market, a roof among skyscrapers.

## What's not here

- How the protective parts of the app work.
- What lives only on Anthropic's servers and is switched on for particular accounts.
- Promises: anything found in the code may change or never come out.
