<p align="center"><img src="logo.png" width="140" alt="Night Release logo: one lit window in a dark office"></p>

<h1 align="center">Night Release</h1>

<p align="center"><b>A 3D office mystery set in Kolhapur. Play alone, or with friends.</b><br>
English · हिंदी · मराठी</p>

You are the new release manager at Owlbyte, a small company with one app and no money. You have ten nights to launch it. Every night at **11:47**, somebody in the office breaks it on purpose.

Keep the app working. Find out who it is.

## Play

**Play here:**  https://night-release.vercel.app/

It runs in the browser on a computer or a phone. There is nothing to install.

New here? Read the **[User Guide](USER-GUIDE.md)**.

## What is in the game

- **Story mode:** 10 nights, clues, people to question, and 5 different endings
- **Play with friends:** share a link or a 4 letter room code
  - *Team against the night:* 2 to 6 players
  - *Secret saboteur:* 3 to 8 players
  - Text chat and voice chat inside the game
- **Three languages:** English, Hindi and Marathi, with recorded voices
- **Costumes, colours and shoes** for you and your team
- **Change roles:** choose who builds the app, tests it, guards the doors or runs the servers. The story and the voices change with your choice.
- **A button tour** on the first night, for both keyboard and touch
- **Works on slow devices:** four graphics settings, from lowest to high, plus auto

## Controls

| Action | Computer | Phone |
|---|---|---|
| Walk | W A S D or arrow keys | Left thumb |
| Look around | Mouse | Right thumb |
| Use or talk | E or click | **Use** button |
| Walk to the next place by itself | G | **Walk** button |
| Change the camera | V | **View** button |
| Big map | M | Tap the small map |
| Case board | C | **Case board** button |
| Help | I | **i** button |
| Pause | P | **II** button |

## Files in this repository

| File | What it is |
|---|---|
| `index.html` | The game |
| `data.bin` | The office, the people and the clothes |
| `voice-en.bin`, `voice-hi.bin`, `voice-mr.bin` | Voices in English, Hindi and Marathi |
| `as-*.bin` (12 files) | Extra voices, loaded only when a player changes roles |
| `logo.png`, `logo-wide.png` | Logo pictures |
| `USER-GUIDE.md` | How to play |

All the files must stay together in the main folder. If one is missing or renamed, the game may not load or a voice may be silent.

## Run it on your own computer

The game must be opened through a small web server. Opening `index.html` with a double click will not work.

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Put it online

It is a static site, so there is no build step and no server code.

**On Render**

1. Create a new **Static Site** and connect this repository.
2. Leave the build command empty.
3. Set the publish directory to `.`
4. Deploy.

When you update the game, replace all the files together. Players may need to refresh the page once.

## Good to know

- **Browser:** use a recent version of Chrome, Edge, Firefox or Safari.
- **Saved games:** progress is saved in the player's own browser. There are no accounts.
- **Friends mode:** players connect to each other directly. It uses the free public PeerJS service to find each other, so it needs internet. Some office or college networks may block it.
- **Voice chat:** the browser asks for permission before it uses the microphone.

## Made with

- [Three.js](https://threejs.org), [PeerJS](https://peerjs.com), [fflate](https://github.com/101arrowz/fflate) and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)
- People and clothes based on [MakeHuman](http://www.makehumancommunity.org) assets, released under CC0
- Voices made with the [Kokoro](https://github.com/hexgrad/kokoro) text to speech model. They are not recordings of real people.
- Fonts: Barlow, Special Elite and Noto Sans Devanagari

This is a work of fiction. The company, the people and the events are made up.
