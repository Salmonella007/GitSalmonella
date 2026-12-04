# GitSalmonella
For Programs and Stuff

## Chat1998 v0.08.06

A retro 1998-style chat room server: chat rooms, voice chat, games, FaceSpace profiles. **Chat1998ACP** is its
Administrator Control Panel. Nothing puts icons on your desktop or in the Start menu, just like the 1998 original.

- [Downloads](#downloads)
- [Windows 10 / 11](#windows-10--11)
- [CachyOS, EndeavourOS, Arch](#cachyos-endeavouros-arch)
- [Flatpak (any Linux)](#flatpak-any-linux)
- [Raspberry Pi 3](#raspberry-pi-3)
- [Other Linux PCs](#other-linux-pcs)
- [Android](#android)
- [First run](#first-run)
- [Chat1998ACP: the control panel](#chat1998acp-the-control-panel)
- [Where your data is kept](#where-your-data-is-kept)
- [Uninstalling](#uninstalling)
- [Building from source](#building-from-source)

---

## Downloads

Files in this repository:

| File | What it is |
|---|---|
| `Chat1998-v0.08.06-Android.apk` | Chat1998 app for Android 5.0 and newer |
| `Chat1998ACP-v0.08.06-Android.apk` | Chat1998ACP control panel app for Android |
| `Chat1998-v0.08.06-source.zip` | Full source code |
| `Arch-PKGBUILD-v0.08.06.zip` | PKGBUILDs for Arch, CachyOS, EndeavourOS |

The larger files are on the [Releases](../../releases) page (GitHub does not allow files over 25 MB in the repository
itself). Each comes for **Chat1998** (the server) and **Chat1998ACP** (the control panel):

| Machine | File |
|---|---|
| Windows 10 / 11, no install | `…-Windows-10-11-portable.zip` |
| Windows 10 / 11, installer | `…-Windows-10-11-Setup.exe` (or both in `Chat1998-v0.08.06-Windows-Setup-files.zip`) |
| CachyOS, EndeavourOS, Arch | `chat1998-0.08.06-1-x86_64.pkg.tar.zst`, `chat1998acp-0.08.06-1-x86_64.pkg.tar.zst` |
| Any Linux with Flatpak | `…-v0.08.06.flatpak` |
| Raspberry Pi 3 / 2 (32-bit Raspberry Pi OS) | `…-linux-armv7l-RaspberryPi.tar.gz` |
| Raspberry Pi 3 / 4 / 5 (64-bit Raspberry Pi OS) | `…-linux-arm64.tar.gz` |
| Other Linux PCs | `…-linux-x64.tar.gz` |
| ShaderGlass source (GPL-3.0, for the Windows CRT look) | `ShaderGlass-1.3.2-source.tar.gz` |

---

## Windows 10 / 11

### Portable (nothing to install)

1. Download `Chat1998-v0.08.06-Windows-10-11-portable.zip`.
2. Right-click it > **Extract All...** Put the folder anywhere: Documents, a USB stick, another drive.
3. Open the folder and double-click **Start Chat1998.bat**.
4. If Windows Firewall asks, allow **Private networks**.

The folder is self-contained: settings, logs and chat data stay inside it, so you can move it to another PC.

### Offline installer

1. Download `Chat1998-v0.08.06-Windows-10-11-Setup.exe` (no internet needed while installing).
2. Double-click it. If **Windows protected your PC** appears, click **More info** > **Run anyway**
   (the installer is not code-signed).
3. Click through. No administrator rights are needed; it installs for your Windows account only,
   by default in `%LOCALAPPDATA%\Programs\Chat1998`.
4. On the last page, leave **Start Chat1998 now** ticked and click **Finish**.

There are no desktop or Start menu shortcuts. To start it later, press **Win + R**, paste
`%LOCALAPPDATA%\Programs\Chat1998` and press Enter, then double-click **Start Chat1998.bat**. You can pin the program to the taskbar yourself if you like.

Chat1998ACP works the same way: `Chat1998ACP-v0.08.06-Windows-10-11-Setup.exe` or the portable zip, then run
**Chat1998ACP.exe**.

---

## CachyOS, EndeavourOS, Arch

```bash
sudo pacman -U chat1998-0.08.06-1-x86_64.pkg.tar.zst
```

Start it in a terminal:

```bash
chat1998
```

Or run it all the time as a service:

```bash
sudo systemctl enable --now chat1998
```

The control panel:

```bash
sudo pacman -U chat1998acp-0.08.06-1-x86_64.pkg.tar.zst
```

```bash
chat1998acp
```

Prefer to build the package yourself? Unzip `Arch-PKGBUILD-v0.08.06.zip`, put the matching `linux-x64.tar.gz` next to
the PKGBUILD and run `makepkg -si`.

---

## Flatpak (any Linux)

The first install downloads the Freedesktop runtime from Flathub, so add Flathub once if you have not:

```bash
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

```bash
flatpak install --user Chat1998-v0.08.06.flatpak
```

```bash
flatpak run net.chat1998.Chat1998
```

The control panel:

```bash
flatpak install --user Chat1998ACP-v0.08.06.flatpak
```

```bash
flatpak run net.chat1998.Chat1998ACP
```

---

## Raspberry Pi 3

Check which Raspberry Pi OS you have:

```bash
uname -m
```

- `armv7l` (32-bit): use `Chat1998-v0.08.06-linux-armv7l-RaspberryPi.tar.gz`
- `aarch64` (64-bit): use `Chat1998-v0.08.06-linux-arm64.tar.gz`

```bash
tar xzf Chat1998-v0.08.06-linux-armv7l-RaspberryPi.tar.gz
```

```bash
cd Chat1998-linux-armv7l && ./start.sh
```

A Pi 3 has 1 GB of memory: the chat server runs fine. The Chat1998ACP control panel on a Pi 3 opens in Chromium
(`sudo apt install chromium-browser` if it is missing).

---

## Other Linux PCs

```bash
tar xzf Chat1998-v0.08.06-linux-x64.tar.gz
```

```bash
cd Chat1998-linux-x64 && ./start.sh
```

---

## Android

1. Download `Chat1998-v0.08.06-Android.apk` on your phone (or copy it over).
2. Open it. Android asks you to allow installing apps from your browser or file manager: allow it, then **Install**.
   (The app is signed with the project's own key, not the Play Store's.)
3. Open **Chat1998**. In the sign-on box, open **Connection settings**, choose **Chat server** and type your server's
   address, for example `http://192.168.1.50:8080`.

The Android app is the chat page; it connects to a Chat1998 server running on a PC or Raspberry Pi. Voice chat works
(Android asks for the microphone the first time). **PC Games** and the **CRT screen** effect need Windows.

`Chat1998ACP-v0.08.06-Android.apk` is the control panel for your phone: tap **Connect**, type the server address
and your C1998 key.

---

## First run

1. Start Chat1998 (see your system above). The window shows the addresses to use.
2. On the same computer open **http://localhost:8080/**.
3. Other computers and phones on your home network use the address it prints, for example
   `http://192.168.1.50:8080/`.
4. For voice chat use the **https** address it prints (port 8443). Your browser warns about the certificate the
   first time, because it is made by your own server: choose **Advanced > Continue**.
5. The first time it starts, Chat1998 makes your **owner key** and saves it as `OWNER-KEY.txt` in the `data` folder
   (see [Where your data is kept](#where-your-data-is-kept)).
   **Keep it private**: it gives full control of your server.

---

## Chat1998ACP: the control panel

1. Start Chat1998ACP.
2. Click **Connect**, type the server address (for example `https://192.168.1.50:8443`) and the key from
   `data/OWNER-KEY.txt`.
3. If it asks whether to trust the server's certificate, check the address is your server and click **Trust**.
4. From the control panel you can manage rooms, accounts, bans, polls, game add-ins and backups, and make
   C1998 keys for your moderators (**Key Gen**).

---

## Where your data is kept

| How you run it | Folder |
|---|---|
| Portable (Windows zip, Linux tar.gz) | next to the program: `config.json`, `data/`, `logs/` |
| Windows installer | `%LOCALAPPDATA%\Chat1998` |
| pacman package (as you) | `~/.local/share/chat1998` |
| pacman package (systemd service) | `/var/lib/chat1998` |
| Flatpak | `~/.var/app/net.chat1998.Chat1998/` |
| Android | inside the app |

Set the `CHAT1998_HOME` environment variable to use another folder.

---

## Uninstalling

- **Portable:** delete the folder.
- **Windows installer:** **Settings > Apps > Installed apps > Chat1998 > Uninstall**. It asks whether to keep your
  chat data.
- **Arch / CachyOS / EndeavourOS:** `sudo pacman -R chat1998 chat1998acp`
- **Flatpak:** `flatpak uninstall net.chat1998.Chat1998 net.chat1998.Chat1998ACP`
- **Android:** long-press the app > **Uninstall**.

---

## Building from source

Unzip `Chat1998-v0.08.06-source.zip`. To run it straight from the source you need Node.js 20 or newer:

```bash
node server.js
```

To build every download yourself (on Linux):

```bash
node release.js
```

The source zip's `README.md` lists the tools each format needs (NSIS for the Windows installers, `zstd` and
`libarchive-tools` for Arch, `flatpak` for Flatpak, the Android SDK build tools and a JDK for the apps).
No Electron and no Gradle are used.
