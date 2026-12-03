# Your music on stream (Mac)

Want your Apple Music playing in the background of your show, with the track on screen and bars dancing along? (Anything goes. Except Madonna. She's cryo-frozen until her next show anyway, let her rest.)

## How it works

```mermaid
flowchart LR
    music["🎵 Apple Music"] --> bgm["🔀 Background Music"]
    bgm --> speaker["🔊 Speaker"]
    bgm -- "as your mic" --> site["💬 Chat site"]
    music -- "track" --> app["💜 Neon Noir app"]
    site -. "how loud" .-> app
    app --> obs["🎬 OBS"]
```

Your music goes to the site as your **microphone**, so your viewers hear it. The app reads the track from Apple Music for the player, and the extension (next to your chat) tells it how loud your broadcast is for the visualizer.

Heads up: this is **pure music, no voice**. That's my setup. If yours looks different, you'll have to figure that part out yourself. 😉

## Set it up once

1. Install **[Background Music](https://github.com/kyleneideck/BackgroundMusic)** (free). It adds a virtual audio device called **Background Music**.
2. Open **Audio MIDI Setup** (Applications → Utilities). Click **+** → **Create Multi-Output Device**, and tick **Background Music** plus the speaker you want to hear it on.
3. In **System Settings → Sound**: **Output** = the new **Multi-Output Device**, **Input** = **Background Music**.
4. On the chat site, pick **Background Music** as your **microphone**.
5. The first time music plays, macOS asks whether the app may control **"Music"**: click **OK**.

> **My comfy tip:** use a **Bluetooth speaker with its own volume knob**. This routing switches off the macOS volume control, so otherwise turning it down in your room turns it down for your viewers too.
>
> *This is no audio-engineering advice in the actual sense.*

Keep the extension running: it switches off the site's voice filter (no more tinny phone-call music) and it's how the visualizer hears your beat. 🎶

## Make it yours

All in the app's **Features** view:

- **Player:** **Audio Player → On stream** shows your track with cover and progress bar at the bottom left (and on Be right back, if you like).
- **Your own text:** every 30 seconds the player swaps the title for two lines of yours, "Now Playing" and a short line. Write them in the **Teaser** card, or switch **Audio Player text** off and the song always stays.
- **Visualizer:** switch on **Visualizer** in the **Audio Player** card and electric bars crackle along right above the player. Bars, width, intensity, sparks and glow live in the **Teaser** card. In Light they turn white with a frosty glow. And on **Be right back** they spread out as a wide band on both sides of your avatar. Very main character. (Classic screen only, not with the live chat, and only while the player shows there too.)

## Something off?

| Problem | What to do |
| --- | --- |
| No music card | Music has to play in the **Music** app. Clicked "Don't Allow" before? **System Settings → Privacy & Security → Automation** → Neon Noir Stream Widgets → turn on **Music**. |
| Viewers don't hear the music | Is **Background Music** the microphone on the site, and in **Sound** the output the **Multi-Output Device** and the input **Background Music**? |
| The visualizer bars don't move | Is the extension running and connected? The browser may want one click on the chat page first (going live counts). |

---

[← Back to the start](../README.md)
