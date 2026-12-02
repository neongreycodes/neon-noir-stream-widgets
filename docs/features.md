# Features

Everything that can light up on your stream, and how to set it up. Everything here is optional: switch on what you like, leave off what you don't.

## The Features view

In the app's **Features** view, every part of the overlay has its own switch: tip and rating banners and cards, tip menu requests, the Dare Wheel, Dice Roll and Slot Spins, the music player (on stream and on Be right back), the visualizer, the teaser and the player's text, and the room chat. Switch something off and OBS follows at once, and the cards at the bottom left close the gap. A card with a **pink border** is on.

## Themes

**Neon Noir Dark** (the default, neon at night) and **Neon Noir Light** (the same street by day). Pick one in the app's **Settings** view, and OBS follows within 2 seconds. Behind the banners, cards and games there's a slowly scrolling neon grid, very 80s, and way lighter on OBS than the old GIF backgrounds ever were.

**Tip:** add `?theme=light` or `?theme=dark` to the OBS browser source URL to fix its look, whatever the app is set to.

---

## The Dare Wheel

![The Dare Wheel spinning on stream after a viewer's tip](../images/dare-wheel-beta.jpg)

My favourite part. The site has its own dare wheel, and honestly? It deserves a bigger stage. So now, whenever a viewer spins it, your stream puts on the show:

- **You're the star.** Your avatar is the dial, the spinner's avatar watches from above, and a neon light circles you until it stops.
- **Everyone sees the dare.** The one the site drew rises in right under you. No hiding, babe.
- **It's a damn spinning wheel.** In neon. Need I say more? 😎

Setup? Two steps, done:

1. **On the chat site:** set up your dares in the site's dare wheel, as usual.
2. **In the app** (Features → **Tips**): turn the **Dare Wheel** switch **on**.

That's it. The site picks the dare, so every OBS source shows the same one. No cheating, I checked with my lawyer. Every spin also updates "Latest Tip", quietly, without a banner.

## Tip menu requests

Someone buys something from your tip menu? Your whole stream gets to know: "**neonwonderland** requested **Wave hello** · 40 tokens", with their avatar and fireworks, just like a tip. "Latest Tip" updates right after.

It's **on** from the start. Rather keep it low-key? Switch **Tip menu requests** off in the **Tips** card, and only "Latest Tip" updates, quietly.

## The teaser

A little side pill with your avatar, above "Latest Tip", and this time it says whatever *you* want: a small **headline**, an **icon** (pick one of ten) and a big line, the **Copy**. Up to 40 characters each, and the pill grows with your text. Out of the box it says "On my profile · See all my rewards" with a little gift. Cute, but make it yours.

In Features → **Teaser**:

1. Write your **Headline** and **Copy** and pick an **icon**.
2. Choose **always** (on screen the whole time) or **every** 1–60 minutes, **for** 5–60 seconds. The bar under the text fills while it's up.
3. Click **Save**, and turn **Teaser on stream** on.

The **live preview** on the card shows your teaser exactly as it looks on stream, and changes as you type. No guessing. While the Dare Wheel spins, the teaser politely waits its turn.

## Dice Roll and Slot Spins

When you roll the dice or spin the slots in chat, the panel drops in at the **top of the stack on the left**, above "Latest Tip", the teaser and the chat box, with your avatar in front. The middle of your stream? That's reserved for you. 😉 Each has its own switch in the **Chat games** card.

---

## Music on stream (macOS)

Your Apple Music track at the bottom left, with cover and progress bar. Switch it on with **Audio Player → On stream**. (Getting your music onto the stream in the first place: [basic setup](setup.md#c-music-on-your-stream-macos).)

### Your own player text

Every 30 seconds the player swaps the song's title for two lines: "Now Playing" and a short line. Write your own in Features → **Teaser**, under **Audio Player text** (**Headline** up to 40 characters, **Line** up to 60), then **Save**. Or switch **Audio Player text on stream** off, and the song always stays.

### The visualizer

Electric bars right above the music player that crackle along with your music: arcs between loud bars, sparks when the beat drops. Very neon, very 80s, very me.

- **Switch it on** in the **Audio Player** card (**Visualizer**). "Latest Rating" and everything above it move up to make room.
- **Make it yours** in the **Teaser** card: Bars, Bar width, Intensity, Rest height, and switches for Arcs, Sparks, Mirrored and Glow. Then **Save**.
- In the **Light** theme the bars are white with a frosty glow.

**How does it hear your music?** OBS never gets your music, the site does (as your "microphone", see the [basic setup](setup.md#c-music-on-your-stream-macos)). So the extension listens along to what your broadcast sends, and only tells the app *how loud* it is. Nothing changes in your stream, nothing gets recorded, and there's nothing to set up in OBS. One heads up: the browser may want one click on the chat page before it lets the extension listen. Going live is a click, so usually the bars just start dancing. 🎶

---

## Be right back

Phone rings, pizza's here, cat's on the keyboard. Life happens. One click and your stream gets a full-screen away screen: your avatar, a "Be right back" banner and the song that's playing, with its cover in the background.

- **Switch it on** in the **extension popup** (easiest, right next to the chat) or in the app (Features → **Be right back**). While it's on, the extension icon shows a **BRB** badge, and the app's **Features** tab a pink dot, so you don't forget you're "away". Been there.
- **Nothing gets lost.** Tips, tip menu requests and Dare Wheel spins that come in meanwhile wait, and play one after another when you're back. Everything else keeps playing under the away screen.
- **Live chat on the away screen:** turn on **Room chat → On Be right back** and the away screen becomes a live chat: the newest message big, its sender's avatar beside it, the name in huge outlined letters, the words lighting up as if read aloud, earlier messages on the right and the last senders in a row below. Each message gets read to the end before the next one comes in; when the chat gets busy, the ones that would have to wait go straight to the list. Your viewers keep talking to each other while you're gone. Like a party in your living room while you're in the kitchen.

## Room chat on stream

Turn on **Room chat → On stream** in the Features view and you get a chat box above "Latest Tip": each message with the sender's small avatar and name, new ones sliding in from below, the site's emojis included. The teaser moves up to make room.

It's **off** until you turn it on, because it shows your viewers' names and messages on your stream. Private messages never appear, they don't go through the room chat. My lawyer insisted I put that in bold. Well, he got the sentence.

---

[← Back to the start](../README.md) · [← Install the widgets](install.md) · [Next: Troubleshooting →](troubleshooting.md)
