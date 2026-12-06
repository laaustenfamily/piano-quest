# Piano Quest

A piano learning game for kids: songs show the **melody, chords and lyrics**, with four levels that build from playing the tune to reading a chord chart like a worship band. Lessons, XP, ranks, stars, streaks and badges keep it fun.

Live at **https://laaustenfamily.github.io/piano-quest/** (iPad: open in Safari, then Share → Add to Home Screen).

## Features

- Built-in songs: public-domain hymns, classics and Christmas carols, plus original pop, worship and lo-fi songs.
- Six lesson stages (foundations, scales and keys, chords, rhythm patterns, licks and fills in several styles, reading and band skills), each finished by a test without glowing keys.
- Printable certificates, a kawaii penguin buddy with unlockable outfits, daily quests, weekly challenges and games (Note Hunt, Ear Detective, Scale Sprint).
- Learn a melody from sheet music: upload a MusicXML (.musicxml/.mxl) lead sheet.
- Send a song: the Send button on any chord-chart or sheet-music song makes a link, and Send all makes one song-pack link with every song. Tapping it (or pasting it into the box under Her songs) adds the song on another device. The song travels inside the link, after the #, so it is never stored on this site.
- Add songs from a chord chart (paste from Ultimate Guitar, church chord sheets or ChordPro files), with capo handling and an "easiest piano key" option.
- Play along with a recording you own: the chords are detected in the browser.
- Listens through the microphone (one note at a time) or a USB piano (Chrome or Edge on a computer).
- Progress is stored in the browser on each device; "Copy progress code" moves it between devices.

Everything runs in the browser from the single `index.html`; no build step. Pushing to `main` publishes the site through GitHub Actions.

Songs added by a user stay on their device and are never part of this site.
