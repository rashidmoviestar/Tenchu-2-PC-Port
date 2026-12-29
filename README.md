# Tenchu 2 PC Port

![The launcher](launcher.png)

*Tenchu 2: Birth of the Stealth Assassins*, running natively on Windows: high resolution, widescreen, high frame rates and no
emulator. It is work in progress, and all 29 missions can be played.

**New: play it with a friend.** The story in [co-op](#co-op) and duels in [versus](#versus), on one screen or [online](#playing-online).

**[Download the newest version](https://github.com/rashidmoviestar/Tenchu-2-PC-Port/releases/latest)**

## What you need

- 64-bit Windows 10 or 11
- An image of your own USA disc (SLUS-00939): a `.cue` file with its `.bin`, or a `.chd`. The game's data is not included.

## Installing

1. Download `Tenchu2-PC-Setup-….exe` from the newest release and run it.
2. Choose your disc image when you are asked. It is read once and is not changed.
3. Press PLAY.

If Windows shows a blue "protected your PC" box, it is because the Setup is not signed with a paid certificate: choose
*More info*, then *Run anyway*.

## Co-op

![Two players choosing their ninja](pictures/co-op-choose.jpg)

Play the story with a second player. Choose CO-OP in the main menu, then each of you picks Rikimaru, Ayame or Tatsumaru.

![Rikimaru and Ayame in split screen](pictures/co-op-split-screen.jpg)

- On one PC the screen is split, side by side or one above the other (*SPLIT SCREEN* in the settings). Online, each of you has the
  whole screen.
- A mission is lost only when both heroes are dead, and the guards look for both of you.
- Co-op has its own save, so your progress alone stays as it is.
- Scenes are skipped when both players want to.
- For now, the second hero speaks with the first one's voice.

## Versus

![Voting for a stage](pictures/versus-vote.jpg)

Fight each other with any of the three heroes. Both players vote for a stage, and every mission is one. If you vote for different
ones, it is decided by chance.

![Rikimaru against Tatsumaru in split screen](pictures/versus-split-screen.jpg)

- You decide how many wins it takes, the time limit, whether there are guards, and which part of the mission you fight in.
- Each round begins somewhere else, with full health and the same items for both.
- A blow from behind hurts three times as much, and the ki meter shows how near your rival is.

### Two players on one PC

Use two controllers, or one controller and the keyboard. *KEYBOARD* in the settings says which player has the keyboard.

## Playing online

![One screen, host online or join online](pictures/online-menu.jpg)

Co-op and versus can both be played by two people on two PCs. You connect directly to each other, without an account or a server.

1. **Both:** install the same version of the game. Each of you needs your own USA disc image, and the same mods if you use any.
2. **The host:** choose CO-OP or VERSUS, then *Host online*, and send your friend the address that is shown. If Windows asks whether
   the game may use the network, allow it.
3. **The friend:** choose the same mode, then *Join online*, and type the address or paste it with Ctrl+V.

![Each player sees their own hero on the whole screen](pictures/online-two-pcs.jpg)

*The same moment on each player's screen.*

If your friend cannot join, look at what the host's page says:

- **Your router did not open the way:** forward UDP port 27025 to the host's PC in the router's settings.
- **Your provider shares your address with others:** let the other player host.
- **You are both in the same house:** use the address after *In the same house* instead.

Online play is new and still being worked on. If a game breaks off or something looks wrong, please open an
[issue](https://github.com/rashidmoviestar/Tenchu-2-PC-Port/issues) and say what you were both doing.

## Updates

The launcher looks for a new version when it starts, shows what is new and installs it when you press UPDATE. Your saves, settings,
mods and game data stay. The patch notes are also on the [releases page](https://github.com/rashidmoviestar/Tenchu-2-PC-Port/releases).

## Something is wrong?

Open an [issue](https://github.com/rashidmoviestar/Tenchu-2-PC-Port/issues). In the launcher, *VERSION* has *COPY FOR A BUG REPORT*, and
*LOG FOLDER* opens the folder with the log.
