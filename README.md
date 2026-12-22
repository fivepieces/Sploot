<img src="icon.png" width="128" alt="A green slime, the Sploot icon">

# Sploot

**Chat avatars for streamers.** Your Twitch chatters show up on stream as little avatars that walk
around, jump, fight and more.

This is an early test version, so expect rough edges. This page has the downloads and the place to
report problems; the source code is not public.

## Download

Get the newest `Sploot-<version>.zip` from the **[Releases page](https://github.com/fivepieces/Sploot/releases)**.
(Skip the "Source code" files that GitHub adds there: they don't contain the app.)

You need a 64-bit Windows 10 or 11 PC, OBS Studio and a Twitch account.

## Set up

1. Right-click the zip, choose **Extract All**, and open `Sploot.exe` in the extracted folder.
2. Click **Sign in with Twitch** at the bottom left and approve the code on the Twitch page.
3. In OBS, add a **Game Capture** source. Set Mode to "Capture specific window", pick the Sploot
   window and tick **Allow transparency**.
4. Press **Start** in Sploot. In OBS, right-click the source and choose Transform > Fit to screen.

You can minimise Sploot while you stream, but don't close it. To change settings, open its window
again and press Esc. The zip has a longer guide in `READ ME FIRST.txt`.

### If Windows shows a warning

Sploot is not signed yet, so Windows doesn't recognise it.

- **"Windows protected your PC"**: click "More info", then "Run anyway".
- **Smart App Control blocked the app**: there is no "Run anyway". Please don't turn Smart App Control
  off for this; Windows may not let you turn it back on.

Only download Sploot from this page.

## What it does with your Twitch account

Sploot reads your chat, follows, subs, cheers and raids, and posts short replies in chat as you (for
example when someone types `!commands`). You can sign out in the app at any time.

## Feedback and problems

[Open an issue](https://github.com/fivepieces/Sploot/issues) and say what you did, what happened and
which version you use. Issues are public. The app's log contains chat messages and names from your
stream, so read through it and remove anything private before you post any of it.
