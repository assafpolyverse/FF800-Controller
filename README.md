# FF800 Controller

A browser-based standalone MIDI controller for the **RME Fireface 800**.

Live version: [FF800 Controller](https://assafpolyverse.github.io/FF800-Controller/)

This project provides a simple Web MIDI control surface for Fireface 800 standalone mode. It is designed to run in a Chromium-based browser and send MIDI commands to the FF800 through a MIDI interface connected to the unit’s MIDI input.

## Features

* Web-based controller for RME Fireface 800 standalone mode
* No install required
* Works from a static HTML page
* Sends MIDI commands using the Web MIDI API
* Remembers the last selected MIDI output port
* Auto-requests MIDI access on page load
* Optional activity log
* FF800-inspired blue/silver hardware-style interface
* Stateless controls, so the interface does not pretend to know the current hardware state

## Controls

The controller currently includes:

### Instrument Channel 1

* Drive
* Limiter
* Speaker Emulation

### Phantom Power

* Phantom 7
* Phantom 8
* Phantom 9
* Phantom 10

### Input Sensitivity

* Lo Gain
* +4 dBu
* -10 dBV

## Requirements

* RME Fireface 800
* A MIDI interface connected to the Fireface 800 MIDI input
* Chrome, Edge, or another Chromium-based browser with Web MIDI support
* HTTPS hosting, or `localhost` for local testing

Safari and Firefox are not recommended because Web MIDI support is limited or unavailable.

## Hardware Connection

Typical setup:

```text
Browser
  ↓
Web MIDI API
  ↓
USB MIDI interface
  ↓
MIDI cable
  ↓
Fireface 800 MIDI In
```

The website sends MIDI from the computer running the browser. It does not communicate with the FF800 over FireWire.

## Fireface 800 Standalone Setup

Before using the controller, the Fireface 800 needs to be configured for standalone MIDI control.

General procedure:

1. Connect the Fireface 800 to a computer via FireWire.
2. Open TotalMix.
3. Enable MIDI control.
4. Configure the routing and settings you want for standalone operation.
5. Flash the current mixer state to the Fireface 800.
6. If using the Channel 1 instrument controls, make sure Input 1 is configured for the front instrument input.
7. Disconnect FireWire.
8. Power-cycle the Fireface 800.

The power-cycle step is important. The FF800 must boot into its standalone configuration before the MIDI control commands will behave as expected.

## MIDI Implementation

The controller sends Mackie Control-style MIDI note messages that the Fireface 800 understands in standalone mode.

| Function            | MIDI note |
| ------------------- | --------: |
| Phantom Mic 7       |        62 |
| Phantom Mic 8       |        63 |
| Phantom Mic 9       |        64 |
| Phantom Mic 10      |        65 |
| Instrument Drive    |        66 |
| Instrument Limiter  |        67 |
| Speaker Emulation   |        68 |
| Input Level Lo Gain |         8 |
| Input Level +4 dBu  |         9 |
| Input Level -10 dBV |        10 |

Most commands are sent as stateless toggle or selection commands. The page does not read the current hardware state from the Fireface 800.

## Important Limitations

### No state readback

The browser cannot know whether phantom power, drive, limiter, or speaker emulation are currently on or off. For that reason, the interface is intentionally stateless.

Pressing a button sends a MIDI command. It does not mean the website knows the resulting state.

### Limiter behavior

The Fireface 800 limiter control may depend on the unit being configured correctly, especially Input 1 being set to the front instrument input. On some setups, the limiter MIDI command may not behave as reliably as Drive and Speaker Emulation.

### Browser permission

Web MIDI access is controlled by the browser. The page requests MIDI access automatically, but the browser may still require manual approval.

For best results, always use the same HTTPS URL so the browser can remember the MIDI permission and selected MIDI port.

## Local Development

Clone the repository and serve it locally:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

`localhost` is treated as a secure origin by browsers, so Web MIDI can work during local development.

## Deployment

This project is a static website. It can be hosted on:

* GitHub Pages
* Netlify
* Vercel
* Any static web server

For GitHub Pages, place the main file as:

```text
index.html
```

Then enable GitHub Pages from the repository settings.

## Safety Notes

Be careful when switching phantom power. Only enable phantom power when connected microphones or equipment can safely receive +48V.

Do not rely on the web interface as a state display. Confirm the actual FF800 hardware state when needed.

## Disclaimer

This is an independent utility for controlling an RME Fireface 800 via MIDI. It is not affiliated with or endorsed by RME.

RME and Fireface are trademarks of their respective owners.
