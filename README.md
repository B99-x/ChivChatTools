# ChivChatTools

*Idea stolen by B99*

Chat tools for **Chivalry 2**, plus a built-in DualSense controller app. It reads your screen and types into game chat
for you. It never touches the game files or memory, so there's nothing for anti-cheat to flag.

## What it does

- **Kill commentary** posts a line in chat when someone dies. You can pick:
  - **My kills:** lines about the people you kill.
  - **Player deaths:** lines when players you follow die.
  - **Head to head:** keeps score between two players (`B99 smoked L96 2-1`). It can play first to 3, 5 or 10 and
    announce the winner.
- **Translate chat** turns foreign messages into English.
  - **Only me (overlay):** a see-through box above the game chat that only you can see. It hides when chat goes quiet.
  - **Post to chat:** posts the English for everyone.
- **Speak their language** translates what you type in game chat:
  - `!arb hello` posts your English and the Arabic.
  - `!arb! hello` posts only the Arabic.
  - `!arb? hello` shows the Arabic to you first, without posting.
  - `!tr-all hello` posts every language at once.
  - Languages: `!arb !turk !rus !ukr !esp !por !fra !ita !ger !pol !ned !rum !cz !chi !jap`.
- **Controller (Relay built in)** makes a PS5 DualSense work as an Xbox controller in any game:
  - Profiles that switch when a linked game starts.
  - Adaptive triggers, gesture macros, stick curves and lightbar colours.
  - Keyboard & mouse mode, with an on-screen notice in game.
- **Hold to spam** repeats a line, or shuffles a set of lines, while you hold a key or controller button. The DualSense
  Mute button works for it.

## Download

Get **ChivChatTools-2.0.0.zip** from [Releases](../../releases/latest). Right-click it > Properties > tick **Unblock**,
then extract it and run `ChivChatTools.exe`. `READ ME FIRST.txt` inside walks you through the one-time setup.

Windows may say "Windows protected your PC". Click **More info**, then **Run anyway**.

## Needs

- Windows 10 or 11.
- Chivalry 2 set to **Windowed Fullscreen**.
- Google Chrome, for the translation features.
- For the Controller tab: the free **ViGEmBus** and **HidHide** drivers (by Nefarius). Close DS4Windows or other
  controller apps first.
