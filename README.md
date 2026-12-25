# telegram-cli

Keyboard-driven terminal client for Telegram built for macOS, Linux, and Android (Termux). It uses a pure black (`#000000`) theme, skips auto-downloading media, and hides public channels by default so you can read messages without getting pulled into feeds.

## Preview

### Desktop terminal (macOS / Linux)
![Desktop Preview](assets/preview-desktop.svg)

### Android (Termux / OneUI)
<p align="center">
  <img src="assets/preview-mobile.svg" alt="Android Mobile Preview" width="340"/>
</p>

## What it does

- Pure black (`#000000`) OLED-friendly theme
- Online and last-seen status in the chat header (for example `• online`, `• last seen today at 11:10`)
- Global search for any Telegram user, public channel, or group (`@username` or keyword)
- Media isn't downloaded automatically; items show up as compact labels like `[Photo #1]` or `[Voice 15s #2]`
- Custom Telegram Premium emojis are indexed as `[Emoji #1]` and can be opened on demand
- On-demand media viewer via `/<id>` (for example `/1`) or `F3`
- Upload photos, videos, audio, or files with `/send <path> [caption]`
- Responsive layout in Termux (fullscreen chat list and fullscreen active chat, toggled with tap or `Esc`)
- Public channels are hidden by default; press `F2` to toggle them

## macOS setup

Works on macOS Terminal, iTerm2, Ghostty, Alacritty, and Kitty.

1. Install Python 3 if needed:
   ```bash
   brew install python git
   ```
2. Clone and run the setup script:
   ```bash
   git clone https://github.com/Nurmuhammad-Xusanov/telegram-cli.git
   cd telegram-cli
   bash setup_mac.sh
   ```
   This creates a virtual environment, installs dependencies, and sets up the launcher at `~/.local/bin/tg`.
3. Add your `TELEGRAM_API_ID` and `TELEGRAM_API_HASH` from [my.telegram.org](https://my.telegram.org) to `.env`:
   ```bash
   nano .env
   ```
4. Launch with `python3 main.py` or `~/.local/bin/tg`.

## Linux setup

```bash
git clone https://github.com/Nurmuhammad-Xusanov/telegram-cli.git
cd telegram-cli
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
nano .env
```

Add your `TELEGRAM_API_ID` and `TELEGRAM_API_HASH`, then run `python3 main.py`.

## Android (Termux) setup

1. Install [Termux (F-Droid)](https://f-droid.org/en/packages/com.termux/) and optionally [Termux:Widget (F-Droid)](https://f-droid.org/en/packages/com.termux.widget/) for a home-screen shortcut.
2. Run:
   ```bash
   pkg update -y && pkg install -y git python && git clone https://github.com/Nurmuhammad-Xusanov/telegram-cli.git && cd telegram-cli && bash setup_android.sh
   ```
3. Add your `TELEGRAM_API_ID` and `TELEGRAM_API_HASH` to `.env`:
   ```bash
   nano .env
   ```
4. Run `tg` in Termux, or add a Termux:Widget shortcut on your home screen and pick **Telegram**.

## Shortcuts and commands

| Key | Action |
|---|---|
| `↑` / `↓` | Move through chat list |
| `Enter` | Open chat (fullscreen on mobile) |
| `Tab` | Switch focus between chat list and message input |
| `Esc` | Return to chat list (or tap `[< Esc]` on mobile) |
| `/` | Focus search bar |
| `F2` | Toggle public channels |
| `F3` | Open most recent media or emoji in system viewer |
| `F5` | Refresh chat list |
| `Ctrl + C` | Quit |

Typed in the message input:

- `/<id>` or `/open <id>` opens media or a custom emoji in your system viewer (Preview on macOS, `xdg-open` on Linux, Samsung Gallery on Android).
- `/send <path> [caption]` (alias `/f <path>`) sends a local file, photo, video, or audio. Example: `/send ~/Downloads/receipt.jpg Monthly payment` or `/send ~/report.pdf`.

## Security note

Do not commit or share `.env` or `data/`. `data/telegram_session.session` holds your active Telegram session token. Both paths are already listed in `.gitignore`.
