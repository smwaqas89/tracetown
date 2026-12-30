# Tracetown

**Where does your internet go?** Enter a website and watch its real, measured journey across the internet, one network at a time.

### [Open Tracetown](https://smwaqas89.github.io/tracetown/)

[![Tracetown](social.jpg)](https://smwaqas89.github.io/tracetown/)

## What it does

- Runs a live route measurement (MTR) and a DNS lookup from a public probe in a city you choose
- Turns the result into a short film: origin, DNS, access network, long-haul routes, exchanges, destination and the reply
- Compares two starting places, or two websites from the same place
- Shares a journey as a link, an image or a 15-second video with sound

## What is real and what is illustrated

Every label in the app says which kind of information it is.

| Label | Meaning |
|---|---|
| Measured | Hops, response times and the DNS answer, from the probe |
| Public record | Network names |
| Estimated | Places, inferred from router names |
| Illustrated | Scenery and travel timing |

The probe is never your own connection. The return path is unknown, and the film says so. A missing reply does not mean a website is offline.

## How it is built

- Static site on GitHub Pages: no server, no framework, no account and no analytics
- One WebGL shader for the globe, the depth-based camera moves and the travelling light
- Web Audio for the sound, and MediaRecorder for in-browser video
- Data: [Globalping](https://globalping.io) for measurements, [RIPEstat](https://stat.ripe.net) for network names, Google Public DNS for name servers

## Created by

**Muhammad Waqas**

Questions, ideas or feedback? [Connect with me on LinkedIn](https://www.linkedin.com/in/smwaqas89).

## Credits

The scenes are AI-generated illustrations, not photographs of real facilities. Globe imagery: NASA Blue Marble and Black Marble. Font: Inter (OFL).

This is a free, non-commercial personal project.
