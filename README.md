# VERSECOM

A second-monitor pilot companion for Star Citizen (Windows): ship encyclopedia with in-game prices and money-making guides, live telemetry from the game's official local telemetry API, a 3D star map of Stanton, Pyro and Nyx, from the systems down to single places, with your party and the way to your tracked contract on it, squads that remember who is in them, guides and patch notes.

## Download

Get the newest build from **[Releases](https://github.com/mercy1234544/versecom/releases/latest)**:

- `VERSECOM-Setup-<version>.exe`: installer (recommended). Adds Start menu and desktop shortcuts and **updates itself** from this page.
- `VERSECOM-<version>-portable.exe`: runs without installing. It tells you when a newer version is out.

Windows may show a SmartScreen warning because the files are not code-signed: choose **More info → Run anyway**.

Your hangar, settings and telemetry passphrase are stored in `%APPDATA%\VERSECOM` and are kept across updates and reinstalls.

## Safety

VERSECOM reads public data (the Star Citizen Wiki, trade prices) and Star Citizen's own local telemetry API (127.0.0.1:2942). Three more things are off until you switch them on:

- **Controls**: a button you press in VERSECOM presses the same one in the game, through that same official API.
- **Voice commands** (since 1.12.0): the speech recognition of Windows listens on your PC, without the internet, only for the words VERSECOM knows. Nothing is recorded or sent, and nothing you say ever presses anything in the game.
- **Detect what I wear** (since 1.7.1): VERSECOM reads the lines about your own armor and guns in the log file the game writes on your PC, which is not official telemetry.

**What others see of you** (since 1.14.0): everybody in your group can see that you are online, away or in the game, or when you were last here, the squads you are in that others can find, and what you tell on your profile. Never where you are, and one press takes you off that list. Where you are, what you fly and what you are doing only your squads and the friends you accept see, until you hide. A live party also sees the condition of your ship, your outfit and where you go next, and over the internet your internet address; leaving it ends that there. Your place and your ship you can keep private in all of them.

**Discord and Twitch** are optional accounts you can connect once your group has set that up, so that others can write to you there. You sign in on their own page, VERSECOM never gets your password, and they are never a way into VERSECOM.

If the game asks for its telemetry passphrase, VERSECOM looks for it in the game's settings file on your PC and suggests it. It never reads game memory, injects anything or touches your RSI account.

This repository hosts releases and the update feed. VERSECOM is a fan-made tool and is not affiliated with Cloud Imperium Games or Roberts Space Industries. Star Citizen® is a trademark of Cloud Imperium Rights LLC.
