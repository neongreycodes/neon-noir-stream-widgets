# Neon Noir Stream Widgets (beta)

![Neon Noir Stream Widgets: your chat, live on stream. Tips, ratings, dares, slots and your music become Neon Noir overlays in OBS, Streamlabs or Meld. Runs on your computer: no accounts, no tracking. Mac · Windows beta.](docs/images/hero-dark.png)

Hey, I'm **Neon Grey** 💜 I stream on **webcammodels.com / cammedia.com**, and at some point I got tired of my stream looking like every other stream. So I built myself a little neon toolbox. It worked so well that I'm sharing it with you.

### ⬇️ [Get the latest release](https://github.com/neongreycodes/neon-noir-stream-widgets/releases/latest)

The app (Mac or Windows) plus the browser extension. **What's new** is always in the release notes on that page.

## How it works

![How it works: your webcam goes into your streaming app (OBS, Streamlabs or Meld), which sends the picture to the chat site as a virtual camera and on to your viewers. The extension passes tips, dares and chat from the site to the paired Neon Noir app, and the app sends overlays back into your streaming app. All on your computer.](docs/images/diagram-dark.png)

The **extension** sits next to your chat and passes on what happens there. The **app** turns it into overlays on a little local web page. Your **streaming app** (OBS, Streamlabs or Meld) puts that page on top of your webcam and sends the whole picture back to the site as your camera. Your viewers see it all.

## Your chat, on your stream

| When… | your stream shows |
| --- | --- |
| someone **tips** | a banner with their animated avatar, confetti (lots), and the **Latest Tip** card |
| someone gives you **5 stars** | a rating banner with stars, and the **Latest Rating** card |
| someone buys from your **tip menu** | "neonwonderland requested Wave hello · 40 tokens", confetti included |
| someone spins your **dare wheel** | the **Dare Wheel**: you're the dial, a neon light circles you, and the chat's dare rises in under you 😎 |
| you spin the **slots** or roll the **dice** | the game at the top of the left column, with your avatar in front |
| your **room chats** | a chat box with avatars and the site's emojis (off until you turn it on; private messages never show) |

**And a few extras:**

- **Teaser:** a little pill in the top-left corner that says whatever you want, and politely steps aside while a banner or the Dare Wheel has the stage.
- **No pile-ups:** tips, ratings, games and dare spins wait their turn, so every moment gets its own spotlight.
- **Be right back:** a full-screen away screen in one click, with your music's electric bars dancing around you, or as a live chat. Tips that come in meanwhile wait until you're back.
- **Two looks:** Neon Noir Dark (neon at night) and Light (the same street by day).

Everything has its own switch in the app's **Features** view, so you only show what you want.

## A better-looking stream

- **Your streaming app builds your picture.** Same camera, same room, but suddenly you get lighting tweaks, crops, scenes and overlays.
- **HD webcam.** The extension asks your camera for HD (720p), and steps down gracefully if it can't.
- **Clean sound.** The extension switches off the site's voice filter, so your music comes through clean instead of sounding like a phone call.

## Bonus: your music on stream (Mac)

Your Apple Music track with cover and progress bar, your own little text, and electric bars that crackle along with the beat. It needs a bit of audio setup once: **[the music guide](docs/music.md)**.

## Install

Four steps: OBS as your webcam, the app, the extension, connect it all. You do it once. On Streamlabs Desktop or Meld Studio instead? Works too, the guide shows you where things are. **[→ The install guide](docs/install.md)**

## 🔒 Your stuff stays yours

No accounts, no tracking, no analytics. Everything runs on your computer: the extension talks only to the app, and the app only to your streaming app. For the visualizer the extension listens along to your broadcast, but it only measures how loud it is: nothing gets recorded or stored. The log keeps only errors, never names or chat lines. Only two little things go online: a peek at this page for updates (when the app starts and every 6 hours), and (Mac) Apple's iTunes search for a missing cover, with just the song title and artist.

*My lawyer just cleared his throat, so: this describes what the app does, it is no legal promise in the actual sense.*

## Something off?

| Problem | What to do |
| --- | --- |
| The extension says **App not running** / **Not paired** | Start the app / enter the pairing code again. |
| The OBS source is **empty** | Is the app running, and the URL the one from the app's **Copy** button? If another program uses the app's port, the app's Settings tell you. Right-click the source → **Refresh**. |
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
