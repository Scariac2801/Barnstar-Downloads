# Barnstar

**Build rockets, fly them somewhere, and try to get everybody home.**

![The front page: a rocket on the pad with the Assembly Building behind it](pictures/title.jpg)

You run the space program at Barnstar Field, on a planet called Loam. The folks who live there are the Stilts. They're birds with long legs and short wings, and they can't fly a lick, which bugs them more than they let on. So they build rockets.

You bolt one together in the Assembly Building, roll it out to the pad, and find out if it works. It might not. That's fine, there's more parts.

**[Download the newest version](https://github.com/Scariac2801/Barnstar-Downloads/releases/latest)** for Steam Deck or Windows.

> **It's early.** These are the first versions anybody can play. It runs on a real Steam Deck and gets a lot of testing by machine, but nobody's played a whole career yet, and the Windows version hasn't been tried on a gaming PC. Expect rough spots.

## What you can do

- **Bring somebody.** Split screen for two: half the screen each, one space program between you. More on that [down here](#two-players).
- **Build** rockets, planes and rovers from 156 parts. Stretch the tanks, resize the engines, cut wings to any shape, and hang it all on hinges and pistons if you want it to move. Bad ideas are allowed, and they come apart where you'd expect.
- **Fly** them by hand, with real orbits. Drop steps, dock two ships, come home hot and hope the shield holds.
- **Or let the autopilot** do it: it climbs to orbit, flies your planned burns, lands and docks. A trip planner works out when to leave and how to get home.
- **Go** to 13 other worlds and moons, land on the ones with ground, and get out and walk around.
- **Catch an asteroid.** The Tracking Dish spots them coming by. Grab one with the claw, or hook a winch to it and hang on.
- **Put up a station or a base,** with rooms that fold out, reactors, and radiators to keep them cool. Your crew can move parts around by hand once they're outside.
- **Run the place:** take jobs, hire a crew, research new parts, do science, and put up bigger buildings.
- **Or don't.** Sandbox gives you every part and no bills.
- **Skip to the trouble.** Eight missions start you partway into a mess and ask you to fix it.
- **Learn it** in five lessons that walk you through building, reaching orbit and getting home.

![Split screen: two rockets going up side by side](pictures/split.jpg)

| | |
|---|---|
| ![Three engines lit on the way up](pictures/flying.jpg) | ![In orbit around Loam](pictures/orbit.jpg) |
| ![Out for a walk on Whit, Loam's moon](pictures/whit.jpg) | ![Building a moon rocket in the Assembly Building](pictures/assembly.jpg) |
| ![A station with its rooms folded out](pictures/station.jpg) | ![Hooked onto an asteroid](pictures/asteroid.jpg) |
| ![Barnstar Field](pictures/site.jpg) | ![Planning a burn on the map](pictures/map.jpg) |

## Two players

Pick **Split screen** on the front page, in the yard, in the shop or on the pause menu, then press A on a second controller. One of you can play on the keyboard and mouse instead.

![Player 1's building a rocket while player 2's out walking on the moon](pictures/split-far.jpg)

- **It's one place, and you both run it.** Same money, same parts, same crew, same save. It opens fine by yourself later.
- **Go wherever you want.** One of you can be in the shop while the other's halfway to the moon.
- **Meet up.** Fly side by side, dock, and ride along on each other's ships. Press the Steady button to take the stick.
- **Time's shared.** If you're both flying and one of you speeds it up, the other gets asked first: D-pad up to go along, down for not yet. Pausing stops both.
- **Quit any time** from the pause menu. Whatever you were flying stays where you left it.

Lessons and missions are for one player. On a Steam Deck, hook the second controller up by Bluetooth or USB and give it the same gamepad layout in Steam.

> Split screen's new in 0.4.0. It's been through a lot of testing with pretend controllers, but nobody's sat down with two real ones yet. If it runs slow, try **Settings**, **Picture**, **Easy on the machine**.

![Two ships about to dock](pictures/split-dock.jpg)

## Get it

### Steam Deck

1. Go to Desktop Mode: Steam button, **Power**, **Switch to Desktop**.
2. Download [Barnstar-SteamDeck.zip](https://github.com/Scariac2801/Barnstar-Downloads/releases/latest/download/Barnstar-SteamDeck.zip).
3. Right-click it, **Extract**, **Extract archive here**.
4. Open the new Barnstar folder, right-click an empty spot, pick **Open Terminal Here**, and type `bash install-deck.sh`. It doesn't need a password.
5. In Steam on the desktop: **Games**, **Add a Non-Steam Game**, tick Barnstar, **Add Selected Programs**.
6. Go back to Gaming Mode. It's in your library under Non-Steam. Leave the compatibility tool off.
7. For the controls, pick Steam's **Gamepad with Mouse Trackpad** layout. The back buttons don't do anything until you set them in Steam's layout editor: G is gear, U is lamps, B is brakes, and Backspace is get-out-of-there.

The same download works on other 64-bit Linux computers.

### Windows

1. Download [Barnstar-Windows.zip](https://github.com/Scariac2801/Barnstar-Downloads/releases/latest/download/Barnstar-Windows.zip).
2. Right-click it, **Extract All**, and put it somewhere that's yours, like Documents. Not Program Files, or it can't update itself.
3. Open the folder and double-click **Barnstar.exe**.

Windows may say it doesn't know who made it, because the game isn't signed. If you're okay with that, it's **More info**, then **Run anyway**.

You'll want Windows 10 or 11 and a graphics card that can do Vulkan or Direct3D 12.

## Updates

The game looks here for a new version when it starts and puts a button on the front page when there's one. It only fetches the parts that changed, checks every piece, and swaps them in with a quick restart. Your saves never get touched. If you'd rather it didn't look, turn that off in **Settings**, **Updates**.

## Buttons

| | Keyboard | Steam Deck |
|---|---|---|
| Fire the next step | Space | A |
| Throttle | Shift and Ctrl, Z full, X off | R2 and L2 |
| Point the nose | W A S D | Left stick |
| Roll | Q and E | L1 and R1 |
| Hold steady | T | B |
| Map | M | View |
| Quick wheel: gear, lamps, brakes, autopilot, trips | buttons on the screen | Hold Y |
| Every Steady heading | buttons on the screen | Hold B |
| Autopilot, and the trip planner | P, O | On the wheel |
| Time faster and slower | . and , | D-pad up and down |
| Quicksave, and go back to it | F5 and F9 | Pause menu |

You can change all of them in **Settings**, **Buttons**.

## If something's off

- **It won't start, or the screen's black:** run it from a terminal with `--rendering-method gl_compatibility` after the name. It looks plainer that way.
- **It runs slow:** **Settings**, **Picture**, **Easy on the machine**.
- **It broke:** [open an issue](https://github.com/Scariac2801/Barnstar-Downloads/issues) and say what you were doing. The game's log helps a lot. It's in `~/.local/share/Barnstar/logs` on the Deck and `%APPDATA%\Barnstar\logs` on Windows. Issues are public, so look the log over first: it can have your computer's user name in it.

Saves, settings and mods live in that same Barnstar folder.

## The fine print

Barnstar is an original game. Its name, people, worlds, parts, art, sounds, music and writing were made for it, and it isn't connected to any other game or company. "Barnstar" is a working title, so the name could change.

It's made with the [Godot Engine](https://godotengine.org) and Jolt Physics, and uses three free typefaces: Saira Condensed, Barlow and B612 Mono. Their licenses come with the game.

This page only holds the downloads. The code lives somewhere else.
