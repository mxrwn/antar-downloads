<p align="center">
  <br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="pictures/antar-dark.svg">
    <img src="pictures/antar-light.svg" alt="Antar" width="190">
  </picture>
  <br><br><br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="pictures/headline-dark.svg">
    <img src="pictures/headline-light.svg" alt="No more “3, 2, 1, play”." width="372">
  </picture>
  <br><br>
  Antar lets friends in different places watch a film together.<br>
  Everyone keeps their own player, and play, pause and skip happen for all of you at once.
  <br><br><br>
  <a href="https://github.com/mxrwn/antar-downloads/releases/latest/download/Antar-setup.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="pictures/download-windows-dark.svg"><img src="pictures/download-windows-light.svg" alt="Download for Windows 10 or 11" width="316"></picture></a>
  <a href="https://github.com/mxrwn/antar-downloads/releases/latest/download/Antar.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="pictures/download-mac-dark.svg"><img src="pictures/download-mac-light.svg" alt="Download for a Mac with an Apple chip, macOS 11 or newer" width="316"></picture></a>
  <br><br>
  <a href="#install">How to install</a> &nbsp;·&nbsp; <a href="https://github.com/mxrwn/antar-downloads/releases/latest">What’s new</a>
  <br><br><br>
</p>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="pictures/film-night-still.webp">
  <source type="image/avif" srcset="pictures/film-night.avif">
  <img src="pictures/film-night.webp" alt="A room in Antar. The film’s picture is cut into four pieces, one for each friend. The pieces line up as everyone gets ready, a countdown runs, and the film starts." width="100%">
</picture>

<br>

## Everyone holds a piece

Open a room, pick a film and send your friends the invite. The film’s picture is cut into pieces, one for each of you. A piece stays dark until its owner is ready. When the last one falls into place, anyone can press play, and the film starts for everybody after a short countdown.

Under each name you see when the film will end for that friend, in their own time zone.

Your rooms stay in Antar, so the next film night is one click away.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="pictures/your-rooms-still.webp">
  <source type="image/avif" srcset="pictures/your-rooms.avif">
  <img src="pictures/your-rooms.webp" alt="The start of Antar with two rooms, Friday night and Sunday club. Behind them, light from a projector passes through glass and turns into colored clouds and stars." width="100%">
</picture>

<br>

## Only the film while you watch

Antar stays out of the picture. When a friend pauses, skips or writes something, you see it for a few seconds over the film, and then it’s gone. If someone loses their connection or falls behind, the others can wait for them.

<img src="pictures/lina-paused.webp" alt="A film in the player. Two messages from friends and the words “Lina paused” stand at the bottom left." width="100%">

<br>

## Keep what you watched

After the film, everyone keeps their piece. Rate it, see what your friends thought, and find every film you’ve watched together on one wall. If you’re done with the file, Antar can delete it to free the space.

<img src="pictures/the-end.webp" alt="The end of the film. The picture is in four pieces again and each friend keeps one." width="100%">

<img src="pictures/your-films.webp" alt="A wall of twelve films watched together, each with its rating." width="100%">

<br>

## What you need

- **A player.** [mpv](https://mpv.io/installation/) or [VLC](https://www.videolan.org/vlc/), whichever you like. IINA and mpv.net work too. Your friends can each use a different one.
- **The film.** Everyone plays their own copy, from their own computer.
- **A computer.** Windows 10 or 11, or a Mac with an Apple chip and macOS 11 or newer. Macs with an Intel chip aren’t supported.

<br>

## Install

Antar isn’t registered with Microsoft or Apple yet, so your computer asks if you’re sure the first time.

### Windows

1. [Download Antar-setup.exe](https://github.com/mxrwn/antar-downloads/releases/latest/download/Antar-setup.exe) and open it.
2. If you see “Windows protected your PC”, click **More info**, then **Run anyway**.
3. Click **Install**, and answer a few short questions while it installs.

### Mac

1. [Download Antar.dmg](https://github.com/mxrwn/antar-downloads/releases/latest/download/Antar.dmg), open it, then open **Install Antar**.
2. When macOS stops it, close the message and go to **System Settings**, then **Privacy & Security**. Scroll down and click **Open Anyway**.
3. Click **Install**, and answer a few short questions while it installs.

That’s the only time. New versions arrive inside Antar, and it only accepts updates that carry Antar’s own signature.

<br>

## Good to know

<details>
<summary><b>Who can enter my room?</b></summary>
<br>

Anyone who has its code or invite link, so share those only with friends. The code itself is never sent to the server.

</details>

<details>
<summary><b>What does Antar send, and where?</b></summary>
<br>

Rooms run on a Syncplay server, by default the public one at syncplay.pl. It receives what a room needs: your name, the film’s file name and length, where you are in the film, and the messages you write. The connection is encrypted when the server supports it. You can choose another server in Settings.

Antar looks up film pictures at TMDB, which you can turn off in Settings, and checks GitHub for new versions.

</details>

<details>
<summary><b>Which languages does it speak?</b></summary>
<br>

English and French. Everyone in a room can use their own.

</details>

<details>
<summary><b>Where is the source code?</b></summary>
<br>

Antar isn’t open source. This page only holds the installers.

</details>

<br>

---

<sub>The films in these pictures are made up. Antar uses <a href="https://github.com/Syncplay/syncplay">Syncplay</a>’s servers for now, but isn’t made or endorsed by Syncplay (<a href="licenses/Syncplay.txt">license</a>). This product uses the TMDB API but is not endorsed or certified by TMDB.</sub>
