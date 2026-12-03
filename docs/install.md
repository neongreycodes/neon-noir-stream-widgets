# Install

Four steps, and you're glowing. You do this once.

## Download

Open the **[latest release](https://github.com/neongreycodes/neon-noir-stream-widgets/releases/latest)** and, under *Assets*, grab the app for your computer **and** the browser extension:

| You have | Download |
| --- | --- |
| a Mac (Intel or Apple Silicon) | `Neon.Noir.Stream.Widgets_…_universal.dmg` |
| a Windows PC (experimental) | `Neon.Noir.Stream.Widgets_…_x64-setup.exe` |
| Chrome, Edge or Brave | `neon-noir-stream-widgets-extension-….zip` |

You also need **[OBS](https://obsproject.com)** (free). Already streaming with **Streamlabs Desktop** or **Meld Studio**? Keep it, [it works too](#not-on-obs).

## 1. OBS as your webcam

1. Install **[OBS](https://obsproject.com)**. In **Settings → Video**, set both resolutions to `1920x1080`.
2. Add a **Video Capture Device** source with your webcam, then right-click it → **Transform → Fit to screen**.
3. Click **Start Virtual Camera**. *Mac, first time:* allow the OBS camera extension in System Settings, restart OBS, click it again.
4. On the chat site, pick **OBS Virtual Camera** as your camera.

## 2. The app

- **Mac:** drag it into **Applications** and open it. macOS says it can't check the app: click **Done**, then **System Settings → Privacy & Security → Open Anyway**. Only once. (The beta isn't registered with Apple yet. My lawyer advised me not to comment further on Apple's paperwork.)
- **Windows:** run the setup. At "Windows protected your PC", click **More info → Run anyway**.

Closing the window doesn't stop the app: it keeps your overlays running from the **NG** icon in the menu bar (Mac) or the system tray (Windows).

## 3. The extension

1. Unzip it and put the folder somewhere it can stay (don't delete it later).
2. Open `chrome://extensions` (or `edge://extensions`, `brave://extensions`), turn on **Developer mode**, click **Load unpacked** and pick the folder.
3. Pin it via the puzzle piece, so its icon is always there.

## 4. Connect it all

1. In the app's **Settings**: type your **chat username** and **Save**.
2. Copy the **pairing code**, click the extension icon, paste it, **Pair**. Both say **Connected**.
3. In OBS, add a **Browser** source on top of your webcam: URL `http://localhost:8787/neonnoirwidgets/` (or just hit **Copy** in the app), size `1920` × `1080`.
4. Switch on what you like in **Features**. Done, you're glowing. ✨

## Not on OBS?

Any streaming app with a **browser source** and a **virtual camera** can wear the neon. The steps stay the same, only the names change:

| In OBS | [Streamlabs Desktop](https://streamlabs.com/streamlabs-live-streaming-software) | [Meld Studio](https://meldstudio.co) |
| --- | --- | --- |
| Video Capture Device | Video Capture Device | Video Device layer |
| Browser source | Browser Source | Browser source |
| Start Virtual Camera | Settings → Virtual Webcam → **Install**, then **Start Virtual Webcam** | turn on its **Virtual Camera** |
| On the site: **OBS Virtual Camera** | **Streamlabs Desktop** | Meld's virtual camera |

Use the same URL and size as in step 4. If the virtual camera doesn't show up on the site, start it first, then reload the site.

## Updates

When the app or the extension says **"Update available"**, update **both**. Install the new app over the old one (your settings stay), replace the contents of your extension folder, and click the reload arrow in `chrome://extensions`.

---

[← Back to the start](../README.md) · [Your music on stream (Mac) →](music.md)
