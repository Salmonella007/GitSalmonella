# Chat1998

A small, self-hosted chat room in the style of late-90s web chats (Yahoo! Chat, AOL rooms, IRC).
It has Win9x-style windows, a Netscape-era browser frame, a Java-applet-style chat panel and
AIM-style Instant Message windows.

* **Log-in box first:** *Create Automatic Guest Account* (random or typed name), *Create LTS Account*, and *Log-in*
* Chat rules page with **Accept / Decline**, then a dial-up "Connecting..." screen
* Themed rooms, plus rooms people make themselves; Back/Forward/Home move between rooms
* Bold/italic/underline, colors, fonts, sizes, smileys, `/me` actions, links
* Chatters list with status, **IM**, **Ignore**, Buddy List, Favorite Rooms
* IM windows with **Warn, Block, Add Buddy, Talk (buzz), Info, Send** and a warning-level meter
* Chat operators (admins): `/kick`, `/announce`, `/topic`, and a **server log viewer**
* **Back-end logging system** (see below), flood/repeat protection, login rate-limiting
* **Voice chat** in every room: Join Voice, Hands-free or hold-to-**Talk**, Mute, mic meter, talking indicator
* **Online games** with other chatters: **8-Ball and 9-Ball Pool** with realistic spin physics, Connect Four,
  Tic-Tac-Toe, plus *Play vs Computer*, coin stakes, ratings, a leaderboard and watching live tables
* **Public Post-Board** under the chat home box: scroll down the page to read it, and keep scrolling to load every
  older post (newest at the top, oldest at the bottom). New posts appear live for everyone. People can delete their
  own posts, and operators can delete any post. Posts are saved in `data/board.json`.
* **Chat1998ACP**, a separate portable **Administrator Control Panel** program that connects with a **C1998 key**
  (see section 3), with **WebNavigator**: the Brave browser with a retro look and the Chat1998 Ad Blocker
* **Real sounds:** the dial-up modem when you log in, and recorded pool hits for the cue, ball clicks, cushions and pockets
* **Courier New** is the default text font (people can still pick another from the font menu)
* **Retro Light** (classic gray Win95) by default, plus **Dark Mode**. Switch it in the **View** menu; each browser remembers its choice.
* **No dependencies.** Plain Node.js, or a portable program with Node built in
* The whole client is **one `.html` file**. Open it from the server, or double-click it

---

## 1. Pick how to run it

### A) Pick a download

Nothing puts icons on your desktop or in the Start menu (the 1998 original didn't either). Each download comes
for **Chat1998** (the chat server) and **Chat1998ACP** (the control panel); `v0.08.08` stands for the version.

| Machine | Download | Start it |
|---|---|---|
| Windows 10 / 11, portable | `Chat1998-v0.08.08-Windows-10-11-portable.zip` | unzip anywhere (a USB stick is fine), double-click **Start Chat1998.bat** |
| Windows 10 / 11, installer | `Chat1998-v0.08.08-Windows-10-11-Setup.exe` | offline installer: no admin rights, installs for your account only, open the program from the folder the installer shows at the end. Remove it in Settings > Apps |
| Windows 11 on ARM (Snapdragon, Surface Pro X) | `Chat1998-v0.08.08-Windows-11-ARM-portable.zip` or `-Windows-11-ARM-Setup.exe` | same as the Windows 10 / 11 downloads above |
| Mac with Apple Silicon (M1 or newer) | `Chat1998-v0.08.08-macOS-Apple-Silicon.zip` | unzip, Control-click **Start Chat1998.command** > **Open** > **Open** (the first time only; it is not signed by Apple) |
| Mac with Intel | `Chat1998-v0.08.08-macOS-Intel.zip` | same as above |
| Debian, Ubuntu, Mint (PC) | `chat1998_0.08.08-1_amd64.deb` | `sudo apt install ./chat1998_0.08.08-1_amd64.deb`, then `sudo systemctl enable --now chat1998` (or run `chat1998`) |
| Raspberry Pi OS 64-bit / 32-bit | `chat1998_0.08.08-1_arm64.deb` / `chat1998_0.08.08-1_armhf.deb` | same as above |
| Arch, CachyOS, EndeavourOS | `chat1998-0.08.08-1-x86_64.pkg.tar.zst` | `sudo pacman -U chat1998-*.pkg.tar.zst`, then `chat1998` (or `sudo systemctl enable --now chat1998`) |
| Any Linux (Flatpak) | `Chat1998-v0.08.08.flatpak` | `flatpak install --user Chat1998-v0.08.08.flatpak`, then `flatpak run net.chat1998.Chat1998` |
| Any Linux PC, portable | `Chat1998-v0.08.08-linux-x64.tar.gz` | `tar xzf Chat1998-*-linux-x64.tar.gz && cd Chat1998-linux-x64 && ./start.sh` |
| Raspberry Pi 4 / 5 or 3 (64-bit OS) | `Chat1998-v0.08.08-linux-arm64.tar.gz` | same as above |
| Raspberry Pi 3 / 2 (32-bit Raspberry Pi OS) | `Chat1998-v0.08.08-linux-armv7l-RaspberryPi.tar.gz` | same as above |
| iPhone / iPad | nothing to download | open your chat's address in Safari, **Share > Add to Home Screen**. Chat1998ACP: the same with `https://<your chat>/acp/` |
| Android 5.0 or newer | `Chat1998-v0.08.08-Android.apk` | install it (allow "unknown apps" for your file manager or browser), then type your chat server's address on the sign-on box |
| Source code | `Chat1998-v0.08.08-source.zip` | see option B and section 8 |

Then open **http://localhost:8080/**. Other computers on your network use the address the program prints,
for example `http://192.168.1.50:8080/`.

The portable folder is self-contained: `config.json`, `logs/` and `data/` live next to the program, so you can move
the whole folder to a USB stick or another machine. Installed copies (Setup.exe, pacman, Flatpak) keep them in your
user folder instead: `%LOCALAPPDATA%\Chat1998`, `~/.local/share/chat1998` (or `/var/lib/chat1998` for the systemd
service) and `~/.var/app/net.chat1998.Chat1998/`. Set `CHAT1998_HOME` to use another folder.

> **Which Raspberry Pi file?** Run `dpkg --print-architecture`: `arm64` -> the arm64 files, `armhf` -> the armhf .deb or
> the RaspberryPi (32-bit) .tar.gz.
> A Pi 3 has 1 GB of memory: the chat server is fine; for Chat1998ACP on a Pi 3, its Control Panel opens in Chromium.

> **Android:** the Chat1998 app is the chat page only (it connects to a Chat1998 server running on a PC or Pi);
> the Chat1998ACP app is the control panel. PC Games and the CRT look need Windows. The apps are signed with the
> project's own key, so the phone asks you to allow installing them.

### B) With Node.js (any OS, 20 or newer)

```bash
node server.js
```

Install Node first if needed: Arch-based `sudo pacman -S nodejs`; Raspberry Pi `sudo apt install nodejs`;
Windows from nodejs.org, then run `start-windows.bat`.

### C) Just the `.html` file

`chatroom.html` (in `dist/`, or `public/` in the source) is the complete chat program in one file.

* **Served by the server.** This is what people normally use when they visit `http://your-server:8080/`.
* **Double-clicked.** The log-in box shows *Connection settings*:
  * **Chat server**: type your server's address (e.g. `http://192.168.1.50:8080`) to chat for real.
  * **Offline demo**: no server needed; pretend chatters keep the rooms busy so you can try everything.

---

### iPhone and iPad

There is no App Store app: every Chat1998 server is itself the iPhone / iPad app. On the phone, open your chat's
address in **Safari** (for example `https://yourname.duckdns.org/`) and tap **Share > Add to Home Screen** for a
full-screen Chat1998 icon. Use the https address for voice chat, because iOS only allows the microphone on secure pages.

**Chat1998ACP on iPhone / iPad:** open `https://yourname.duckdns.org/acp/` (or `http://<server>:8080/acp/` at home)
and add it to the Home Screen the same way. It is the full Control Panel, fitted to a phone screen. Saved servers
stay on that device.

## 2. Voice chat and games

### Voice chat
Click **Join Voice** under the message box. Then either hold **Talk** (or hold the <code>`</code> key) while you speak,
or tick **Hands-free** to leave your mic on. **Mute** silences everyone else. People in voice have a little
microphone next to their name, and their name lights up green while they talk. Up to `voiceMax` (8) people per room.

Browsers only allow the microphone on **secure (https) pages**, so the server also runs an https port
(**8443** by default) with a certificate it makes for itself the first time it starts (`data/tls-cert.pem`).

* Open `https://<server-ip>:8443/` for voice chat. The first time, the browser says the connection is
  "not private". That's expected for a self-made certificate: click **Advanced -> Proceed**.
* If someone clicks Join Voice on the plain `http://...:8080` address, Chat1998 offers to switch them over.
* `http://localhost` and the double-clicked `chatroom.html` count as secure already.
* On the internet address that Chat1998 sets up for you (section 7, `https://yourname.duckdns.org/`) voice chat works
  with no warning at all, because that address has a real certificate.
* If the server's IP address changes, delete `data/tls-cert.pem` and `data/tls-key.pem` and restart.

Audio goes **directly between the browsers** (WebRTC); the server only passes along the connection setup.
On a home network that just works. For people on different networks, add a STUN server, and for strict
networks a TURN server, in `iceServers`, e.g. `[{ "urls": "stun:stun.l.google.com:19302" }]`.

### Games
Click **Games** (next to Change Room), use the **Games** button in the top bar, right-click a chatter and pick
**Challenge to Pool / Connect Four / Tic-Tac-Toe**, or type `/play pool bob` (`pool`, `c4`, `ttt`).
The other person gets an **Accept / Decline** box. Each game opens in its own window with turn indicators,
in-game chat, **Resign** and **Rematch**. Results are announced in the room (*"🏆 alice beat bob at Pool!"*).
**Play vs Computer** works any time, even in the offline demo.

**Pool: 8-Ball and 9-Ball.** The physics works like a "real 3D" pool game:
* Balls **skid, then grip the cloth and roll**, so a center hit stops dead on a short straight shot (a stop shot).
* The **Spin** picker under the table (click the white ball, or use W A S D) sets where the cue hits:
  top = **follow**, bottom = **draw** (the cue ball spins back), sides = **english**. English changes how the
  ball comes off a cushion, slightly throws the object ball, and pushes the cue ball off line a little.
* The balls are drawn **in 3D**: lit, shaded, and visibly turning as they roll. The cue ball has red dots so you can see its spin.
* **Aiming:** move the mouse. The dotted line and ghost ball show the hit, the yellow line shows where the
  object ball goes, and the blue line shows where the cue ball goes (it changes with follow and draw). Fine-tune
  with the mouse wheel or arrow keys (hold Shift for extra fine). Press and **pull back** for power, then release.
  On a phone, tap to aim, then drag back.
* **Ball in hand:** after a foul, drag the white ball anywhere (on the break, anywhere left of the line).
* **8-Ball:** open table until someone pots, then solids or stripes; sink the 8 last.
  **9-Ball:** always hit the lowest ball first; sinking the 9 on a legal shot (even a combo or on the break) wins.
* **Shot clock** (off, 20, 30 or 45 seconds, chosen in the challenge). Running out of time gives the other player ball in hand.
* **On fire:** sink 2 balls in a row (without missing or fouling) and the cue ball catches fire, with flames, a
  burning trail and a whoosh. The fire grows the longer the streak goes, and goes out on a miss, a foul or a timeout.
* The physics uses real-world values: the cloth slows a rolling ball by about 0.13 m/s², as on tournament cloth,
  and cushions give back less on hard hits. It runs at 480 steps a second in real time, so balls move at the same
  speed on a 60 Hz screen, a 144 Hz gaming monitor or a slow PC. Fast-spinning balls get motion blur, like on video.
* Both players' browsers calculate every shot exactly the same way, and the shooter's browser also sends a
  snapshot afterwards to keep them matched.

**Coins and ratings (LTS accounts):** every LTS member starts with 1,000 coins and gets a +100 **daily bonus**.
Challenge someone for 50 to 1,000 coins, and the winner takes the stake. Games between two LTS members are
**ranked** (Elo rating, one per game). A result only counts when both players' browsers agree on the
winner, so nobody can fake a win. See the **Leaderboard** tab. Guests play friendly games.
Stats are kept in `data/stats.json`.

**Watching:** the **Tables** tab in the Game Room lists live games. Double-click one to watch; you'll be caught
up to the current position instantly. The room is told when a game starts so people can come and watch.

**Game window:** turn arrow, groups or the next ball, a stake/ranked badge, in-game chat with **Quick chat**
phrases, **Resign** and **Rematch** (or **New Game** against the computer).

**Poolians:** the Game Room's **Poolians** tab is for the separate *Poolians Real 3D Pool* desktop game. Save
your Poolians name, open the download page, and invite the room or one person to meet you there.

**Adding your own game:** each game in `chatroom.html` is a function `MyGame(stage, ctx)` that draws into
`stage`, calls `ctx.send(move)` when the local player moves, and returns `{ onMove(move), botMove(), stop() }`.
Add it to `GAME_INFO` and `GAME_IMPL` in `chatroom.html`, and to `GAME_TYPES` in `server.js`.
`onMove(move, instant)` is also used to replay a game for watchers (`instant` = skip animation).
The Pool, Connect Four and Tic-Tac-Toe code are working examples.

## 2b. facespace - profiles, friends and layouts

Click the **facespace** button in the chat toolbar (between Rooms and Print), or open
`http://<server>:8080/facespace/`. facespace is a mid-2000s style social network that lives on your Chat1998 server:

* **Log in with your Chat1998 screen name** (LTS account). New people can sign up on facespace; that makes their
  Chat1998 account too. Everyone's first friend is the server's operator (the first name in `admins`).
* **Profiles** the old way: name, picture, headline, mood, Contacting box, facespace URL, Interests, Details,
  Schools, "is in your extended network", latest blog entries, Blurbs (About me / Who I'd like to meet),
  Friend Space (Top 4 to Top 40), Friends Comments, and a **profile song** player. "Online Now!" shows people who
  are in the chat or on facespace.
* **Friends** (requests, approve/deny, Top Friends order, favorites, block), **comments** (friends only),
  **blogs** with moods and comments, **bulletins** to all your friends, **mail** (inbox, sent, reply, forward),
  **browse** (women/men, ages, online now, with photos, sort) and **search**, up to 40 **photos**.
* **Layouts** (Home > Change Layout): 12 built-in looks plus the 56 Pimp My Profile layouts, a live preview, and
  advanced settings: page background color/picture (repeat, position, fixed, size), page border, **banner**
  picture, profile and column **sizes**, box color/see-through/**picture**/border/round corners/glow, title bar and
  cell colors, fonts/sizes/colors/glow for text, headings and your name (rainbow glitter, scrolling), link colors,
  picture frame, cursor, scrollbar colors, show/hide any section, **your own text boxes** (each with its own
  colors, picture, border, font and height), and a box for **your own CSS layout code**. Old codes that use
  `body`, `table table table`, `.nametext`, `.whitetext12`, `.orangetext15`, `.contactTable` work, and so does
  pasting `<style>` code into About Me.
* HTML is allowed in profiles, comments, blogs and mail (bold, fonts, colors, pictures, links, `<marquee>`,
  `<blink>`), but scripts, forms, frames and anything that runs code are removed, and the page only runs its own
  script. Pictures: JPG/PNG/GIF/WEBP up to 4 MB; songs MP3/OGG/M4A/WAV up to 12 MB; 80 MB per member.
* **Favorite 28** (Friends > Favorite 28): a public, numbered list of your 28 favorite friends, 1 to 28, shown at
  the top of your friends page and linked from your Friend Space. Pick a friend for each spot (picking someone who
  is already listed swaps the two), or copy your Top Friends. Unfriending someone takes them off the list.
* Operators (names in `admins`) see an **Operator** bar on every profile: reset layout, clear profile text,
  remove pictures, remove song, and can delete any comment, blog comment or bulletin. Bans, the word filter and maintenance
  mode apply to facespace too. Turn facespace off with `"facespaceEnabled": false` (or in Chat1998ACP > Multimedia).
* Saved in `data/facespace.json`, pictures and songs in `data/facespace-uploads/`. Chat1998ACP backups include
  facespace (not the picture files; copy that folder too).
* The numbered layouts load their pictures from pimp-my-profile.com, so they need internet. If a picture is gone,
  the normal contact links come back.

## 2c. Retro Screen - ShaderGlass (Windows) and Screen Effects

**ShaderGlass** (<https://github.com/mausimus/ShaderGlass>, GPL-3.0, by mausimus) puts real GPU shaders over a
window. The Windows downloads of Chat1998 and Chat1998ACP include it (unchanged, in the `ShaderGlass` folder) and
**start it by themselves with the zfast-crt shader**:

* **Chat1998 server (Windows):** every chat or facespace window opened in a browser on the server computer gets
  the CRT look. Settings in `config.json` or Chat1998ACP > Multimedia: `"shaderGlassEnabled"` (default true),
  `"shaderGlassShader"` (zfast-crt, zfast-crt-curvature, crt-royale, crt-geom, crt-guest-advanced, crt-lottes, crt-easymode, newpixie-crt,
  scanline, vhs, ntsc-vcr, gameboy, ega) and `"shaderGlassHideWhenInactive"`.
* **Chat1998ACP (Windows):** over the control panel window and WebNavigator. The **CRT** toolbar button turns it on
  and off; **Tasks > Retro Screen (ShaderGlass)** picks the shader, the pixel size and which windows.
* ShaderGlass follows the window and lets clicks through. Because ShaderGlass always stays on top, it is put away
  while you minimize the window or use another program, and comes back with Chat1998 (about a second).
  Closing the ShaderGlass window yourself turns it off for that window until it is opened again. Press M on it for
  its own menu (1,200+ shaders). A small PowerShell loop (no window) watches which browser window is in front.
* Needs Windows 10 2004+ and a DirectX 11 GPU. It changes only how the windows look on that computer.
* **Screen Effects** (View > Screen Effects in the chat) work in any browser on any computer: CRT monitor,
  scanlines, Trinitron, green or amber terminal, VHS tape and laptop LCD, drawn by the page itself.
* **Building:** put the official `ShaderGlass-<version>-win-x64` folder in `build-cache/shaderglass/` (the build
  checks ShaderGlass.exe against the official release) and its source code as
  `build-cache/shaderglass/ShaderGlass-<version>-source.tar.gz`. `node release.js` copies the source code to
  `dist/`. **ShaderGlass is GPL-3.0, so publish that source file wherever you publish the Windows downloads.**

## 2d. Your own games - My Games and PC Games

**My Games (upload your own web games).** In the Game Room, *My Games* > *Upload...* takes an HTML5 game: a `.zip`
with `index.html` and its files, or one `.html` file. Programs (`.exe`) are refused.

* Every upload is **private**: only the person who uploaded it sees it and can play it.
* **Two people can play a two-player game online** when both have it: both uploaded the same game (the server
  matches identical files), or the owner pressed *Share* so everyone can play it. With `gameShareApproval` on, an
  operator approves shares first (Game Room > My Games, or Chat1998ACP > Game Add-ins).
* Each player's browser runs its own copy; moves go through the Game Room like the built-in games: challenges,
  coins and ratings for LTS members, the leaderboard, watching (watchers need the game too).
* One-player games get a high score list; a top-10 score is announced in the room.
* Games run in a locked sandbox (their own blank origin, scripts only, files only from their own folder), so a game
  can't see the chat page, the player's login, cookies, the chat's API or other websites.
* How to make one: the **Game Kit** at `/games/sdk/README.html` and `public/games-sdk/c1998.js`. Two example games
  come shared with everyone: *Matchstick Nim* (two players, with a computer opponent) and *Bug Squash* (one player).
* Files: `data/game-addons.json` and `data/game-addons/`. Identical uploads share one copy on disk.

**PC Games (the Chat1998 Launcher's three plug-in spots).** The **Chat1998 Launcher** (*Setup...* in the PC Games
tab downloads it; it is also in the Windows package) is a small Windows launcher with three plug-in spots:
**1 SkiFree**, **2 3D Pinball Space Cadet**, **3 Pocket Tanks Deluxe**. Each player drags the folder of their own
official copy onto its spot (it is copied into `%LOCALAPPDATA%\Chat1998\Launcher\Plug-ins`), and the launcher finds
the game's program by itself. Play from the launcher or from the Game Room's *PC Games* tab. Nothing is uploaded
or shared. *Pocket Tanks Deluxe* can be played
online: invite someone, and when they accept the game opens on both PCs; the person who invited hosts the game in
Pocket Tanks' own online play and the other person gets the host's address (copied to the clipboard). The host's
router may need to let the game through. Turn the slots off with `pcGamesEnabled: false`.

## 3. Chat1998ACP - the Administrator Control Panel

A separate portable program (download `Chat1998ACP-<your system>`) that looks like the Windows 98 Control Panel.
It runs on any computer that can reach your Chat1998 server: the server itself, or your desktop.

**Brave is built in.** Every Chat1998ACP download carries its own copy of the Brave browser (1.98.60) in the
`Brave/` folder, so nothing needs to be installed, even on a computer that has never had Brave. The Control Panel
opens in a Brave app window and WebNavigator uses the same copy, each with its own profile in `Chat1998ACP-data/`.
Your normal browser and any Brave you already have are not touched.

* Windows: Brave 1.98.60 from Brave's official Windows zips (`brave-v1.98.60-win32-x64.zip`, and `-win32-arm64.zip` for Windows on ARM); every Brave file is signed by Brave Software, Inc.
* Mac: `Chat1998ACP.app` (Apple Silicon or Intel, ad-hoc signed) uses the Brave you have installed, or your normal
  browser. Drag it to Applications; the first time Control-click > Open. Settings: `~/Library/Application Support/Chat1998ACP`.
* iPhone, iPad, or any browser: the Chat1998 server serves the Control Panel itself at `/acp/`
  (e.g. `https://yourname.duckdns.org/acp/`). Add it to the Home Screen for an app icon. Saved servers stay in that
  browser; the offline C1998 Key Generator works there on https (or localhost).
* Linux x64 and Raspberry Pi (arm64): Brave's official Linux zips, checked against Brave's published SHA-256.
* The built-in Brave does **not** update itself; download a newer Chat1998ACP now and then for security fixes.
* Ubuntu 23.10 and newer block Brave's security sandbox until it is set up once. Chat1998ACP tells you and gives you
  the command (`sudo chown root:root Brave/chrome-sandbox && sudo chmod 4755 Brave/chrome-sandbox`); until then the
  Control Panel opens in your normal browser. Raspberry Pi OS, Arch, CachyOS, EndeavourOS and Debian need nothing.
* Downloads are about 250-290 MB because of Brave. Windows may show a SmartScreen warning the first time
  (Chat1998ACP.exe is not code-signed): More info > Run anyway.

**Connect:** the first time Chat1998 starts, it prints an **owner C1998 key** and saves it in `data/OWNER-KEY.txt`.
In Chat1998ACP: **File > Connect**, enter `https://<server-ip>:8443` (or `http://<server-ip>:8080`) and the key.
The first https connection shows the server certificate's fingerprint and asks you to trust it (pinned from then on).

**Control Panel items:** Overview (live stats, people-online graph, live log feed) · General & Logins (site name,
message of the day, guest/sign-up switches, **maintenance mode**, limits) · Multimedia (voice, https, games, board)
· Server & Logging · **Keywords** (blur or block words) · **Users** online (IP addresses, message, kick, ban) ·
**Accounts** (add, reset password, make operator, set coins, delete, export) · **Rooms** (create, topic, clear,
close) · **Polls [beta]** (people vote right in the chat) · History (every log, searchable) · Chat Operations
(announcements, pop-up messages, MOTD, maintenance) · **Banned IPs** (IP, IP range like `192.168.1.*`, or name;
timed or forever) · Post-Board · Games (stop games, leaderboards) · **facespace** (members, sign-ups,
friendships, comments, blogs, bulletins, mail, photos, songs, profile views, storage, most-used layouts, top
members; reset a layout, clear text, remove pictures/song/posts, wipe a profile, delete comments, bulletins and
blog entries) · **C1998 Keys** · Backup.

**C1998 keys** look like `C1998-XXXXXX-XXXXXX-XXXXXX-XXXXXX`. Each has a role (viewer, moderator, admin, owner) and an
optional expiry date, and is signed with the server secret `data/c1998.secret`, so it can't be faked or edited.
**Tasks > C1998 Key Generator** makes keys either *through the server* (owner key needed; they show up in C1998
Keys with a label) or *offline* with the server secret. Revoke a key any time in C1998 Keys. Every Control Panel
action is written to the audit log with the key that did it.

**WebNavigator** (Tasks > WebNavigator, or the Browser button) is the real **Brave** browser, in its own portable
profile, with:
* the **Chat1998 Retro Light** theme (navy title bar, gray toolbar; Dark Mode if the ACP is in Dark Mode)
* the retro **WebNavigator start page** with Brave Search
* the **Chat1998 Ad Blocker** (red AD shield button): blocks about 45,000 ad servers and 4,900 trackers from
  **EasyList** and **EasyPrivacy**, and hides about 13,600 kinds of leftover ad boxes. Pause it for one site
  or turn it off from its button. Refresh the lists with `node acp/build-adblock.js` before building.
* **Brave Shields** stay on too

Brave can only be recolored by a theme, not rearranged, so its toolbar keeps Brave's layout with Chat1998 colors.
The Control Panel itself has the full Netscape / Windows 98 look.

Settings live next to the program in `Chat1998ACP-data/` (saved servers, keys encrypted; trusted certificates; the
WebNavigator profile), so the whole folder is portable.

## 3b. Become a chat operator (admin)

1. In `config.json`, set `"admins": ["sysop"]` to the screen name you want (it can be a list).
2. Start the server, click **Create LTS Account** and register that exact name.
3. You'll show up as **@sysop**. Type `/help` to see your extra commands:
   `/kick name reason`, `/announce text`, `/topic text`, `/logs` (or **Options → Server Logs...**).

Guests can't take admin names or names that belong to LTS accounts.

---

## 4. The logging system

Everything is plain text, one line per event, in `logs/`. A new file starts every day, and files older than
`logRetentionDays` (default 30) are deleted automatically.

| File | What's in it |
|---|---|
| `logs/server-YYYY-MM-DD.log` | startup/shutdown, logins (with IP), joins, room creation, disconnects, errors |
| `logs/audit-YYYY-MM-DD.log` | account creation, **failed logins**, **flood blocks**, kicks, warns, announcements, topic changes, who viewed logs |
| `logs/chat/<room>-YYYY-MM-DD.log` | full transcript of each room (turn off with `"logChat": false`) |
| `logs/games-YYYY-MM-DD.log` | game challenges, starts, watchers, results, stakes and coins paid |
| `logs/board-YYYY-MM-DD.log` | message board posts (with IP address) and deletions |
| `logs/pm-YYYY-MM-DD.log` | private messages, **off by default** (`"logPrivateMessages": true` to enable) |

Example lines:

```
2026-12-01 16:27:49 [INFO ] login user=alice_99 type=guest ip=192.168.1.23
2026-12-01 16:31:47 [AUDIT] kick by=sysop user=spammer ip=192.168.1.40 reason=flooding
2026-12-01 16:27:55 <alice_99> hi sysop!! B) <3
```

Watch live: `tail -f logs/server-*.log` (Linux) or open the file in Notepad. Operators can also read
every log in the browser through **Options → Server Logs...**.

---

## 5. `config.json`

| Key | Default | Meaning |
|---|---|---|
| `siteName` | `Chat1998` | name in the title bar and dialogs |
| `port`, `host` | `8080`, `0.0.0.0` | where to listen (`PORT`/`HOST` env vars override) |
| `rooms` | 6 rooms | permanent rooms and their topics |
| `defaultRoom` | `Lobby` | where people land |
| `allowUserRooms`, `maxRooms` | `true`, `40` | let chatters make rooms (removed when empty) |
| `admins` | `["sysop"]` | operator screen names (must be LTS accounts) |
| `showRules` | `true` | show the Accept/Decline rules page after log-in |
| `maxMessageLength` | `400` | longest message |
| `historySize` | `25` | recent lines shown when you enter a room |
| `sessionTimeoutSec` | `45` | how long a dropped connection keeps your name |
| `logDir`, `dataDir` | `logs`, `data` | folders (relative to the program) |
| `logLevel` | `info` | `debug` also logs every PM's sender/recipient (not the text) |
| `logChat`, `logPrivateMessages` | `true`, `false` | transcript logging |
| `logRetentionDays` | `30` | delete older logs (0 = keep forever) |
| `trustProxy` | `false` | set `true` behind your own nginx/Caddy so logs show the real IP (not needed for the built-in Caddy) |
| `internet` | `{"enabled": false, ...}` | internet access with the built-in Caddy (section 7): `domain`, `email`, `duckdnsToken`, `upnp`. Set it up with the wizard or Chat1998ACP > Internet |
| `allowCors` | `true` | lets the double-clicked `.html` connect to the server |
| `https` | `{"enabled": true, "port": 8443}` | secure port for voice chat; add `"cert"`/`"key"` file paths to use your own certificate |
| `voiceMax` | `8` | most people in one room's voice chat |
| `iceServers` | `[]` | STUN/TURN servers for voice across different networks |
| `gamesEnabled` | `true` | turn the Games feature on or off |
| `boardEnabled`, `boardMax` | `true`, `2000` | turn the message board on or off; most posts kept (oldest are dropped) |
| `gameUploads` | `members` | who can upload games: `off`, `operators`, `members` (LTS accounts) or `everyone` |
| `gameShareApproval` | `true` | shared games need an operator's OK first |
| `gameUploadMaxMB` | `25` | largest game upload (1-200 MB) |
| `pcGamesEnabled` | `true` | the PC Games slots (SkiFree, Pinball, Pocket Tanks, each player's own copy) |

Restart the server after editing.

---

## 6. Running it all the time

### Debian, Ubuntu, Raspberry Pi OS, Arch (packages)

The `.deb` and Arch packages install a `chat1998` service: `sudo systemctl enable --now chat1998`. Its data is in
`/var/lib/chat1998` (owner key: `sudo cat /var/lib/chat1998/data/OWNER-KEY.txt`). The service may open ports 80/443
for the bundled Caddy (`AmbientCapabilities=CAP_NET_BIND_SERVICE`).

### Portable build on Linux / Raspberry Pi (systemd)

```bash
sudo useradd -r -m -d /opt/chat1998 chat1998
```

```bash
sudo cp -r Chat1998-linux-arm64/* /opt/chat1998/ && sudo chown -R chat1998: /opt/chat1998
```

```bash
sudo cp chat1998.service /etc/systemd/system/ && sudo systemctl enable --now chat1998
```

Check it: `systemctl status chat1998` and `journalctl -u chat1998 -f`.
(Use `Chat1998-linux-x64` on a PC. If you run from source with Node, change `ExecStart` in the service file.)

Firewall, if you use one, open both ports: `sudo ufw allow 8080,8443/tcp` or `sudo firewall-cmd --add-port=8080/tcp --add-port=8443/tcp --permanent && sudo firewall-cmd --reload`.

### Windows 10 / 11

Put a shortcut to **Start Chat1998.bat** in `shell:startup` (Win+R, type `shell:startup`).
When Windows Firewall asks, allow **Private networks**.

---

## 7. Opening it to the internet

On your home network it works as-is. To let friends in from anywhere, **Chat1998 sets up the internet side by
itself** (Windows, Mac, Linux and Raspberry Pi) with [Caddy](https://caddyserver.com) (Apache-2.0), which ships
unchanged in the `Caddy` folder of every server download.

**First run:** Chat1998 opens the **Internet Connection Wizard** in your browser (any time later:
`http://localhost:8080/setup`, on the server computer only). Pick one:

* **A free DuckDNS name** - sign in at [duckdns.org](https://www.duckdns.org/), add a name, paste the name and your
  token into the wizard. Your chat becomes `https://yourname.duckdns.org/`.
* **Your own domain** - point an A record at your home internet address (the wizard shows it) and type the name.
* **Only my home network** - nothing changes; run the wizard again whenever you like.

Click **Go Online** and Chat1998 does the rest, showing each step with a tick:

1. writes `data/caddy/Caddyfile` (`yourname.duckdns.org { reverse_proxy 127.0.0.1:8080 }`) and starts Caddy, which
   serves https on port 443 and sends port 80 to https;
2. asks your router to forward **TCP 80 and 443** to this computer (UPnP). If the router says no (UPnP off), the
   wizard tells you the exact rule to add in the router's settings;
3. keeps your DuckDNS name pointed at your home connection (every 5 minutes);
4. gets a free certificate from Let's Encrypt (kept in `data/caddy/storage`) and renews it by itself.

Windows Firewall asks about `caddy.exe` once: click **Allow access** (or **Allow in Firewall** in the wizard). On a
Mac click **Allow** if asked. On Linux the packages let Caddy use ports 80/443; for the portable build run
`sudo setcap cap_net_bind_service=+ep Caddy/caddy` once (the wizard shows this if it is needed), and
`sudo ufw allow 80,443/tcp` if you use ufw. A Pi without a screen: use Chat1998ACP > Internet (https). Caddy starts and stops with Chat1998, and the
chat believes `X-Forwarded-For` only on requests that came through its own Caddy, so logs, bans and the ACP show
real IP addresses. Chat1998ACP shows all of this, and changes it, in **Internet (https)**, and connects to
`https://yourname.duckdns.org` with no certificate prompt.

* Forward only 80 and 443, not 8080 or 8443.
* Keep an operator account and watch `audit-*.log`.
* Already run your own web server? Leave internet access off, use `chat.example.com { reverse_proxy localhost:8080 }`,
  then set `"trustProxy": true`.
* The wizard warns when your provider uses CGNAT (no public address of your own); then ask the provider for one.

---

## 8. Building the portable programs yourself

`build.js` downloads the official Caddy release for each system from GitHub the first time (kept in
`build-cache/caddy/`) and stops if its SHA-512 is not the one Caddy published (pinned in `build-caddy.js`).

```bash
node build.js
```

Builds all seven (win-x64, win-arm64, darwin-arm64, darwin-x64, linux-x64, linux-arm64, linux-armv7l) into `dist/`.
Mac builds are ad-hoc signed with `codesign` on a Mac or [rcodesign](https://github.com/indygreg/apple-platform-rs)
(`cargo install apple-codesign`) elsewhere. To build only some: `node build.js linux-arm64 win-x64`.
The script downloads the official Node runtime from nodejs.org the first time and caches it in `build-cache/`.

Chat1998ACP is built the same way:

```bash
node build-acp.js
```

The builder bundles Brave from `build-cache/`: `brave-win64/` (Brave's official `brave-v<version>-win32-x64.zip` unzipped, or Brave Portable; or set `BRAVE_PORTABLE_DIR`), `brave-winarm64/` (`brave-v<version>-win32-arm64.zip` unzipped),
`brave-linux-x64/` and `brave-linux-arm64/` (unzipped official releases from
<https://github.com/brave/brave-browser/releases>, with the zips kept beside them so the version is read from the name).
If no portable Brave is found for Windows, `acp/BraveBrowserSetup*.exe` is included instead.

Installers, Linux packages and Android apps are made from those builds:

```bash
node build-packages.js windows deb arch flatpak
node build-android.js
```

They need (Debian/Ubuntu names) `nsis`, `dpkg`, `libarchive-tools`, `zstd`, `flatpak`, `ostree`, and for Android
`android-sdk-build-tools android-sdk-platform-23 apksigner dalvik-exchange` plus a JDK. No Gradle, no Electron.
The first Android build makes a signing key in `build-cache/android/`: keep it private and keep a copy, because
updates of the app must be signed with the same key. It is never put in the source zip.

### Version numbers

Every release has a version label like **v0.08.02**, kept in the `VERSION` file. To make a new release of
everything (server, Chat1998ACP and the source zip) with the next number:

```bash
node release.js
```

That turns v0.08.02 into v0.08.03 (after .99 comes the next middle number: v0.08.99 -> v0.09.00), builds everything
and names the packages with it, e.g. `dist/Chat1998-v0.08.03-Windows-10-11-portable.zip` and `dist/Chat1998ACP-v0.08.03-Android.apk`
(every download in the table in section 1, plus the source zip). `--no-packages` skips the installers, Linux packages and Android apps.
Older packages in `dist/` are removed, and each release is noted in `BUILD-HISTORY.txt`. Other options:
`--minor` (v0.09.00), `--major` (v1.00.00), `--set 0.10.00`, `--same` (rebuild without a new number),
`--server-only`, `--acp-only`. `node build.js` and `node build-acp.js` on their own use the current number.

The version shows in the server window when it starts, on the chat sign-on box and in Help > About Chat1998, at the
bottom of every facespace page, in Chat1998ACP (Overview > "server version", Help > About, which also says if the
server is a different version), in each package's README.txt and in the Windows file properties of Chat1998ACP.exe.

## Files

```
server.js            the server (HTTP + Server-Sent Events)
lib/logger.js        logging system
lib/accounts.js      LTS accounts (scrypt-hashed passwords in data/accounts.json)
lib/selfsigned.js    makes the https certificate for voice chat (no OpenSSL needed)
lib/stats.js         coins, daily bonus, Elo ratings and leaderboards (data/stats.json)
lib/acp.js           everything Chat1998ACP can do (/api/acp/...), bans, keyword filter, polls
lib/c1998key.js      C1998 keys: make and check (shared with Chat1998ACP)
acp/host.js          Chat1998ACP program (local-only web server + Brave launcher)
acp/ui/              Chat1998ACP pages (Control Panel)
acp/brave/           WebNavigator: retro themes, start page, Chat1998 Ad Blocker
acp/build-adblock.js refreshes the ad blocker lists from EasyList / EasyPrivacy
build-acp.js         makes the portable Chat1998ACP
public/chatroom.html the entire client, one file
VERSION              the release number (v0.08.02); release.js / version.js update and read it
lib/shaderglass.js   starts ShaderGlass over Chat1998 windows on Windows (server and Chat1998ACP)
build-shaderglass.js puts the official ShaderGlass into the Windows packages
lib/caddy.js         internet access: runs the bundled Caddy, DuckDNS updates, setup wizard back end
lib/upnp.js          asks the router to forward ports 80 and 443 (UPnP)
public/setup.html    the Internet Connection Wizard (http://localhost:8080/setup)
build-caddy.js       puts the official Caddy (checksum-checked) into the Windows package
lib/facespace.js     facespace: profiles, friends, comments, blogs, bulletins, mail, uploads (/facespace/, /fs/api/)
public/facespace/    facespace pages (index.html, app.js, style.css, layouts.json, img/)
lib/addons.js        game add-ins: uploads, sharing, high scores, the sandboxed game files (/games/, /api/addons/)
public/games-sdk/    the Game Kit (c1998.js, README.html) and the two example games
public/games-launcher/ the Chat1998 Launcher for the PC Games slots (Windows, PowerShell)
config.json          settings
build.js             makes the portable programs
build-packages.js    Windows installers (NSIS), Arch .pkg.tar.zst + PKGBUILDs, Flatpak bundles
build-android.js     the Android apps (android/: MainActivity.java, AcpBridge.java, bridge-android.js)
release.js           numbers and builds a whole release, plus the source zip
chat1998.service    systemd unit
start-windows.bat    start from source on Windows
```

## Credits

* Pool and dial-up sounds: trimmed from the recordings supplied for Chat1998.
* facespace logo and toolbar icon: supplied for Chat1998. Numbered profile layouts: generated at Pimp My Profile
  (https://www.pimp-my-profile.com/), credited on every profile that uses one.
* ShaderGlass by mausimus (https://github.com/mausimus/ShaderGlass), GPL-3.0, shipped unchanged; its shaders are
  from the RetroArch shader library (https://github.com/libretro/slang-shaders), each under its own license.
* Caddy by Matthew Holt and the Caddy contributors (https://caddyserver.com), Apache-2.0, shipped unchanged in
  the Windows download of Chat1998 (source: <https://github.com/caddyserver/caddy>).
* Ad and tracker lists: EasyList and EasyPrivacy (https://easylist.to), GPLv3 / CC BY-SA 3.0.
* Brave is a trademark of Brave Software, Inc. The bundled Brave is unmodified (MPL 2.0, source at
  <https://github.com/brave/brave-browser>).
