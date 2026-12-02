# Neon Noir Stream Widgets (beta)

Hey, I'm **Neon Grey** 💜 I stream on **webcammodels.com / cammedia.com**, and at some point I got tired of my stream looking like every other stream. So I built myself a little neon toolbox. It worked so well that I'm sharing it with you.

## ⬇️ Download

### **[→ Get the latest release](https://github.com/neongreycodes/neon-noir-stream-widgets/releases/latest)**

Under *Assets*, grab the app for your computer **and** the browser extension:

| You have | Download |
| --- | --- |
| a Mac (Intel or Apple Silicon) | `Neon.Noir.Stream.Widgets_…_universal.dmg` |
| a Windows PC (experimental) | `Neon.Noir.Stream.Widgets_…_x64-setup.exe` |
| Chrome, Edge or Brave | `neon-noir-stream-widgets-extension-….zip` |

You also need **[OBS](https://obsproject.com)** (free).

## How it works

```mermaid
flowchart LR
    site["💬 Chat site"] -- "tips, ratings, dares…" --> ext["🧩 Browser extension"]
    ext --> app["💜 Neon Noir app<br/>your overlays"]
    app -- "browser source" --> obs["🎬 OBS<br/>webcam + overlays"]
    cam["📷 Your webcam"] --> obs
    obs -- "virtual camera" --> site
```

The **extension** sits next to your chat and passes on what happens there. The **app** turns it into overlays on a little local web page. **OBS** puts that page on top of your webcam and sends the whole picture back to the site as your camera. Your viewers see it all.

## Your chat, on your stream

| When… | your stream shows |
| --- | --- |
| someone **tips** | a banner with their animated avatar, confetti (lots), and the **Latest Tip** card |
| someone gives you **5 stars** | a rating banner with stars, and the **Latest Rating** card |
| someone buys from your **tip menu** | "neonwonderland requested Wave hello · 40 tokens", fireworks included |
| someone spins your **dare wheel** | the **Dare Wheel**: you're the dial, a neon light circles you, and the chat's dare rises in under you 😎 |
| you spin the **slots** or roll the **dice** | the game at the top left, with your avatar in front |
| your **room chats** | a chat box with avatars and the site's emojis (off until you turn it on; private messages never show) |

**Extras:** a **teaser** pill that says whatever you want · **Be right back**, a full-screen away screen in one click (even as a live chat), and the tips that come in meanwhile wait until you're back · two looks, **Neon Noir Dark** and **Light**.

Everything has its own switch in the app's **Features** view, so you only show what you want.

## A better-looking stream

- **OBS builds your picture.** Same camera, same room, but suddenly you get lighting tweaks, crops, scenes and overlays.
- **HD webcam.** The extension asks your camera for 1080p, and steps down gracefully if it can't.
- **Clean sound.** The extension switches off the site's voice filter, so your music comes through clean instead of sounding like a phone call.

## Bonus: your music on stream (Mac)

Your Apple Music track with cover and progress bar, your own little text, and electric bars that crackle along with the beat. It needs a bit of audio setup once: **[the music guide](docs/music.md)**.

## Install

### 1. OBS as your webcam

1. Install **[OBS](https://obsproject.com)**. In **Settings → Video**, set both resolutions to `1920x1080`.
2. Add a **Video Capture Device** source with your webcam, then right-click it → **Transform → Fit to screen**.
3. Click **Start Virtual Camera**. *Mac, first time:* allow the OBS camera extension in System Settings, restart OBS, click it again.
4. On the chat site, pick **OBS Virtual Camera** as your camera.

### 2. The app

- **Mac:** drag it into **Applications** and open it. macOS says it can't check the app: click **Done**, then **System Settings → Privacy & Security → Open Anyway**. Only once. (The beta isn't registered with Apple yet. My lawyer advised me not to comment further on Apple's paperwork.)
- **Windows:** run the setup. At "Windows protected your PC", click **More info → Run anyway**.

Closing the window doesn't stop the app: it keeps your overlays running from the **NG** icon in the menu bar (Mac) or the system tray (Windows).

### 3. The extension

1. Unzip it and put the folder somewhere it can stay (don't delete it later).
2. Open `chrome://extensions` (or `edge://extensions`, `brave://extensions`), turn on **Developer mode**, click **Load unpacked** and pick the folder.
3. Pin it via the puzzle piece, so its icon is always there.

### 4. Connect it all

1. In the app's **Settings**: type your **chat username** and **Save**.
2. Copy the **pairing code**, click the extension icon, paste it, **Pair**. Both say **Connected**.
3. In OBS, add a **Browser** source on top of your webcam: URL `http://localhost:8787/neonnoirwidgets/` (or **Copy** it from the app), size `1920` × `1080`.
4. Switch on what you like in **Features**. Done, you're glowing. ✨

**Updates:** when the app or the extension says **"Update available"**, update **both**. Install the new app over the old one (your settings stay), replace the contents of your extension folder, and click the reload arrow in `chrome://extensions`.

## 🔒 Your stuff stays yours

No accounts, no tracking, no analytics. Everything runs on your computer: the extension talks only to the app, and the app only to OBS. For the visualizer the extension listens along to your broadcast, but it only measures how loud it is: nothing gets recorded or stored. The log keeps only errors, never names or chat lines. Only two little things go online: a peek at this page every 6 hours for updates, and (Mac) Apple's iTunes search for a missing cover, with just the song title and artist.

*My lawyer just cleared his throat, so: this describes what the app does, it is no legal promise in the actual sense.*

## Something off?

| Problem | What to do |
| --- | --- |
| The extension says **App not running** / **Not paired** | Start the app / enter the pairing code again. |
| The OBS source is **empty** | Is the app running, and the URL exactly as above? If another program uses the app's port, the app's Settings tell you. Right-click the source → **Refresh**. |
| Tips show, but **slots and dice don't** | Your chat username in the app must match your name on the site. |
| The **Dare Wheel** doesn't spin | Turn it on in **Features → Tips**. Your dares live in the site's dare wheel. |
| No **OBS Virtual Camera** on the site | Start the virtual camera in OBS first, then reload the site. |

Still stuck? Click **Show log** in the app and send me the `app.log`.

## Talk to me 💬

This is a **beta**: things may break, and that's what betas are for. **Windows** is still experimental (no music widget there yet), so Windows friends, your feedback helps me the most.

- **Bugs:** open an [issue](https://github.com/neongreycodes/neon-noir-stream-widgets/issues), or DM me on webcammodels.com when I'm online, Fan Mail when I'm offline.
- **Ideas, questions, show and tell:** come hang out in [Discussions](https://github.com/neongreycodes/neon-noir-stream-widgets/discussions). Using a widget on your stream? Show me, I'd love to see it! 💜

No question is too small, beginners are very welcome. Be kind: everyone is welcome here, whoever you are. 🌈

---

Music overlay based on [apple-music-obs-overlay](https://github.com/m-shintaro/apple-music-obs-overlay) by Shintaro Matsumoto (MIT). Uses the Inter Display font (SIL OFL 1.1), Font Awesome 4.7 (SIL OFL 1.1 / MIT), canvas-confetti (ISC), Magic UI's Retro Grid (MIT) and audiocn's Electric Bar Visualizer by OrcDev (MIT).

Made with love (and too much neon) by Neon Grey. 💜
