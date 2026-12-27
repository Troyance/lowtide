# Escape the Vape

A game about getting through cravings and quitting vaping, made by a friend of yours. It's a work in progress, so some parts are rough or unfinished, and your feedback is wanted.

You play someone on their first day without their vape, in **Lowtide**, a little bay town slowly getting swallowed by a sweet-smelling fog called the Haze. You walk around town, meet people, fish, solve puzzles, explore caves, a marsh and an old lighthouse, and face cravings in turn-based fights. You never kill a craving: you cope with it, talk it down, or outlast it, because that's how real cravings work.

There's also an **arcade mode**: survive 3 minutes of cravings in a dodge box. It's meant for when a real craving hits, since they usually peak and fade in about that long.

It runs in a terminal window, drawn in chunky pixel art. That sounds odd, but it looks like a normal little game once it's open.

**This repo only holds the finished game.** You don't need to clone it or install anything else. The steps below download it and get it running.

---

## what you need

- **A Mac** (macOS 11 or newer, Apple Silicon or Intel) **or a Windows PC** (Windows 10 or 11, 64-bit).
- A keyboard. No controller or mouse support.
- Sound is optional but nice (waves, wind, music). Headphones work great.
- About 10 MB of space.

Nothing else: no Rust, no Git, no accounts.

---

## Mac: install and play

### 1. open Terminal

Press **Cmd + Space**, type **Terminal**, and press **Return**.

### 2. paste this and press Return

```sh
cd ~ && curl -fL -o etv-mac.zip https://github.com/Troyance/lowtide/releases/latest/download/escape-the-vape-mac.zip && unzip -oq etv-mac.zip && rm etv-mac.zip && open "escape-the-vape/Play Escape the Vape.command"
```

That downloads the game into a folder called `escape-the-vape` in your home folder, unzips it, and starts it in a new window. Downloading it this way means macOS won't block it.

### 3. make the window big

The game draws the town in little pixels, so bigger is better (see [the window](#the-window)). Click the green button at the top left of the window, or press **Cmd + minus** a few times to shrink the text and fit more in.

### playing again later

Open Finder, go to your home folder (**Cmd + Shift + H**), open **escape-the-vape**, and double-click **Play Escape the Vape**. Drag it to your Dock to make it easy to find.

### if you downloaded the zip in your browser instead

macOS blocks apps from unknown developers that come from a browser: you'll see "Apple could not verify..." or "can't be opened". To fix it:
1. Double-click **Play Escape the Vape** once and dismiss the warning.
2. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to the message about it. Enter your password.
3. Do the same for `etv` if it asks again.

Or, in Terminal, run this once (change the path if you unzipped somewhere else):

```sh
xattr -dr com.apple.quarantine ~/Downloads/escape-the-vape
```

### smoother walking (optional)

The built-in Terminal app works, but walking is a bit choppy: one step per key repeat, and no diagonals. Terminals that report when you let go of a key walk smoothly. The game is played and tested in **[Ghostty](https://ghostty.org)** (free). After installing it, run the game from Ghostty:

```sh
~/escape-the-vape/etv
```

kitty and WezTerm work as smoothly too.

---

## Windows: install and play

### 1. open PowerShell

Press the **Windows key**, type **PowerShell**, and press **Enter**. Not as administrator; the normal one is fine.

### 2. paste this and press Enter

Right-click in the window to paste.

```powershell
$ProgressPreference='SilentlyContinue'; iwr https://github.com/Troyance/lowtide/releases/latest/download/escape-the-vape-windows.zip -OutFile "$env:TEMP\etv.zip"; Expand-Archive -Force "$env:TEMP\etv.zip" $env:USERPROFILE; Remove-Item "$env:TEMP\etv.zip"; & "$env:USERPROFILE\escape-the-vape\Play Escape the Vape.bat"
```

That downloads the game into `C:\Users\<you>\escape-the-vape`, unzips it, and starts it. If you have Windows Terminal (built into Windows 11), the window opens maximized.

### 3. make the window big

If it isn't already, maximize the window. **Ctrl + minus** shrinks the text so more of the town fits. **F11** goes fullscreen in Windows Terminal.

### playing again later

Open File Explorer, go to `C:\Users\<you>\escape-the-vape`, and double-click **Play Escape the Vape**. To make a desktop shortcut, right-click it → **Show more options** → **Send to → Desktop**.

### if you downloaded the zip in your browser instead

Unzip it first: right-click → **Extract All**. Don't run it from inside the zip. Windows may show **"Windows protected your PC"** because the game isn't from a big publisher. Click **More info**, then **Run anyway**. You only have to do this once.

### get Windows Terminal (Windows 10)

Windows 11 has it already. On Windows 10 the game runs in the old console window, which works but looks worse. Install **Windows Terminal** free from the Microsoft Store, and the launcher will use it automatically.

---

## the window

- **Bigger is better.** Around 160 columns × 48 rows or more looks best. Shrinking the font (Cmd/Ctrl + minus) gives you more town.
- If the window is too small, the town falls back to a plainer text map. Make it bigger and the pixels come back.
- You can resize at any time; the game redraws.

## controls

**In town:**

| key | what it does |
|---|---|
| arrow keys or **W A S D** | walk |
| **Enter**, **Space** or **E** | talk, look, use, pick things up, continue |
| **I** | party, items and gear |
| **Z** | zoom out to see more |
| **Esc** or **Q** | pause menu: party, items, quests, notebook, **save and quit** |

**Fights** are menus: pick with the arrow keys and **Enter**. When the craving attacks, you dodge in a box with the arrow keys or WASD.

**Arcade:** arrow keys or WASD to move, **Space** to dash (once you've bought it), **P** to pause, **Q** to quit.

The game saves as you go. Quitting from the menu is always safe.

## the vape-free clock

The game has a real-life vape-free clock that starts the first time you open it. Your streak and the money you've saved give small in-game **bonuses only**, and logging a slip never takes anything away. If you don't vape, ignore it. **Settings** has the daily cost (what you used to spend), sound and difficulty.

---

## updating

Run the same paste-in command from step 2 again. It replaces the game files and **keeps your save**, which lives somewhere else (below). New builds are listed on the [Releases page](https://github.com/Troyance/lowtide/releases).

## your save

- **Mac:** `~/Library/Application Support/escape-the-vape/save.json`
- **Windows:** `%APPDATA%\escape-the-vape\data\save.json`. Paste that into File Explorer's address bar to go there.

Copy that file somewhere to back it up.

**Starting the story over:** **Settings → Story → start over**, then press **y**. It keeps a copy of your old story next to your save (`save.json.story-backup`), and your vape-free clock and arcade progress stay. To wipe *everything*, delete the save file.

## uninstalling

Delete the `escape-the-vape` folder in your home folder, and the save folder above if you want your save gone too. That's everything; nothing else gets installed.

---

## troubleshooting

**Boxes, question marks or broken-looking pictures.** The terminal's font is missing some characters. On Mac, the default Terminal font is fine. On Windows, use Windows Terminal, whose default font (Cascadia Mono) has everything.

**The picture is tiny text instead of pixels.** The window is too small. Maximize it and press Cmd/Ctrl + minus.

**Colors look wrong or washed out.** Use a modern terminal: Mac Terminal, Ghostty, Windows Terminal. The old Windows console can look off.

**Walking is choppy, or holding a key only moves once.** That's the Mac Terminal app. See [smoother walking](#smoother-walking-optional). Tapping works fine too.

**No sound.** Check your volume and output device, and that sound is on in **Settings**. If there's no audio device, the game just plays silently.

**On Mac: "zsh: permission denied".** Run `chmod +x ~/escape-the-vape/etv` and try again.

**On Windows: the window flashes and closes.** Open PowerShell and run the game directly so you can see the message:
```powershell
& "$env:USERPROFILE\escape-the-vape\etv.exe"
```

**Antivirus is upset.** Small unsigned games sometimes get flagged. It's safe; allow it, or ask before playing.

**Something else broke, or something felt off?** Tell the friend who sent you this. Screenshots help, and so do notes like "I got stuck at the lighthouse" or "this fight was way too hard". This is exactly the kind of feedback the game needs.
