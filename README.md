# Same Scene

Movie night for two people in different places. One of you plays a movie in Firefox on a Mac, the other opens a link in Chrome on Windows or Android, and you both watch the same picture while you talk. There is no account to create, and a movie file you play is never uploaded to a server.

**[Open Same Scene](https://mohsinakh.github.io/same-scene/)**

![The Same Scene home page](docs/home.png)

## What it does

- **Two ways to share.** Play a movie file from your computer, or share a window.
- **Three separate streams.** Movie, voice and camera are independent, so each person can set the movie and voice volume separately.
- **A room you keep.** The invite does not expire. Send it once and use it every movie night.
- **Mic and camera start off.** Nobody is seen or heard until they choose to be.
- **A quiet player.** Controls hide after three seconds. `F` toggles full screen, `M` mutes the movie, and `↑` `↓` change its volume.
- **Louder soundtracks.** The host can boost the movie's sound for the guest up to 400%, with a limiter and a live level meter.

## Start a movie night

**Host (Firefox on macOS)**

1. Click **Start a movie night** and send the guest invite.
2. Choose a movie file. MP4 with H.264 video and AAC sound is a good first choice.
3. Press play, and keep the tab visible while you watch.

**Guest (Chrome on Windows or Android)**

1. Open the invite and tap **Join movie night**.
2. If there is no sound, tap **Enable sound**.

Headphones on both sides prevent echo.

To share a movie that plays on a website or in VLC, the host needs one extra piece of free software, because Firefox cannot capture sound from a window. The steps are in [Host setup: movie sources and sound](docs/host-audio.md). Streaming services that protect their video may show a black picture, and Same Scene does not work around that.

## How it works

```text
Host: Firefox                                       Guest: Chrome
  movie file or window ──── movie ────────────────►  watches
  microphone, camera   ◄─── voice and camera ─────►  microphone, camera

            both connect through VDO.Ninja signaling;
      a relay carries the encrypted media if a direct link fails
```

The app is plain JavaScript with no build dependencies. A movie file is drawn to a canvas and sent live over WebRTC, together with its sound. The connection is handled by the [VDO.Ninja SDK](vendor/README.md), which is included in this repository.

| File | What it does |
|---|---|
| `app.js` | The room, player, sharing and sound |
| `core.js` | Rooms, invites and saved settings, with no browser interface code |
| `scripts/` | Local server and static build |
| `tests/` | Unit tests and optional browser tests |
| `vendor/` | The VDO.Ninja SDK, unmodified |

## Privacy

- There is no movie storage, chat history, recording or analytics.
- The room name and its random 192-bit key are in the part of the link after `#`, which browsers do not send to the web host.
- **Anyone with the full invite can enter the room**, so share it privately. A new room gets a new invite, but links to the old one keep working.
- On a direct connection, the two of you can see each other's IP address.
- Fonts load from Google Fonts, and VDO.Ninja provides the signaling and relay servers.

## Run it locally

You need Node.js 22 or later. There is nothing to install.

```bash
git clone https://github.com/mohsinakh/same-scene.git
cd same-scene
npm run dev        # http://127.0.0.1:4173
npm run check      # syntax check and unit tests
```

A local invite works only on your own computer. Deploy the app to invite someone else, because browsers require HTTPS for the microphone and camera.

<details>
<summary>Browser tests</summary>

Install Playwright and its browsers, start `npm run dev`, then run:

```bash
node tests/browser.mjs                    # Chromium on both sides
TEST_FIREFOX=1 node tests/browser.mjs     # Firefox host, Chromium guest
```

`PLAYWRIGHT_PATH` selects a local Playwright module and `CHROMIUM_PATH` a Chromium executable.

</details>

## Host your own

`npm run build` writes a static site to `dist/`.

- **GitHub Pages:** push to `main`, then choose **Settings → Pages → Source → GitHub Actions**. The included workflow checks, builds and publishes the site.
- **Cloudflare:** run `npm run build`, then `npx wrangler login` and `npx wrangler deploy`.

Neither one needs a database, a media server or a paid service.

## Known limits

- **Two people only.** A second guest on the same invite would collide with the first.
- Host and guest are roles for people who trust each other, not protected accounts.
- The host's tab must stay visible, and a phone must stay unlocked with Chrome open.
- Browser tests have passed with a Firefox host and a Chromium guest, using simulated cameras and microphones. BlackHole, Windows Chrome and a physical Android phone still need testing on real devices.

Groups are the next big step. They need separate streams for each person, control over who can join, and probably a server to forward the video.

## Credits

Connections use the [VDO.Ninja SDK](vendor/README.md) 1.6.2 under the [MPL-2.0 license](vendor/LICENSE-MPL-2.0.txt).

---

[Mohsin Abbas](https://github.com/mohsinakh) · [Portfolio](https://mohsinkhan.online) · [LinkedIn](https://www.linkedin.com/in/mohsin-abbas-7252b126b)
