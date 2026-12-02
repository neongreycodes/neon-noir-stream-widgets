# Troubleshooting

Something's off? Don't worry, most hiccups are quick to fix.

| Problem | What to do |
| --- | --- |
| The extension popup says **App not running** | Start the app (Applications / Start menu). |
| The popup says **Not paired** | Enter the pairing code from the app's settings window again. |
| Ratings and tips appear, but **slots / dice don't** | Check the **chat username** in the app: it must match your name on the chat site. |
| The **Dare Wheel doesn't spin** | Is the **Dare Wheel** switch **on** in the **Tips** card? It plays spins of the **site's** dare wheel, so your dares are set up on the site, not in the app. Are the app *and* the extension both up to date? |
| A **tip menu request** shows no banner | Is **Tip menu requests** on in the **Tips** card? Switched off, only "Latest Tip" updates, quietly. |
| The **teaser** doesn't show | Is **Teaser on stream** on in the **Teaser** card, and your text saved? Set to **every** n minutes, it waits that long between shows, and it steps aside while the Dare Wheel spins. |
| **Mac:** the **visualizer** bars don't move | Is **Visualizer** on in the **Audio Player** card? It hears what your broadcast sends, so pick **Background Music** as the microphone on the site (see the [basic setup](setup.md#c-music-on-your-stream-macos)) and keep the extension running and connected. The browser may need one click on the chat page first. Windows has no visualizer yet. |
| The **room chat** doesn't show | It's off by default: turn on **Room chat → On stream** (or **On Be right back**) in the Features view. Private messages never show, that's on purpose. |
| Something I switched off still shows / something's missing | Check its switch in the Features view: a card with a pink border is on. |
| The **Browser Source URL** card says the **port is in use** | Another program got there first, often an old copy or another local tool. Close it, and the app starts the overlays by itself, it keeps trying. |
| The browser source in OBS is **empty** | Is the app running? Does the **Browser Source URL** card show a warning? Is the URL exactly `http://localhost:8787/neonnoirwidgets/` (the old `/chat/` and `/music/` addresses are gone)? Right-click the source → **Refresh**. |
| **Mac:** no music card | Music must be playing in the **Music** app. If you clicked "Don't Allow" before: System Settings → Privacy & Security → Automation → Neon Noir Stream Widgets → turn on **Music**. |
| The site doesn't offer **OBS Virtual Camera** | Click **Start Virtual Camera** in OBS first, then reload the chat site's page. **Mac:** check that the OBS camera extension is allowed in System Settings. |
| Viewers **don't hear the music** (Mac) | Is **Background Music** picked as the microphone on the site? In System Settings → Sound, is the output the **Multi-Output Device** and the input **Background Music**? Is the extension running? |
| Something else | In the app's settings window, click **Show log** and send me the `app.log` file (DM, Fan Mail or a GitHub issue). It holds only errors, never names or chat lines. |

---

[← Back to the start](../README.md) · [← Features](features.md)
