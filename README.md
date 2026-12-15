# For Ritika — Secret Santa Stardust Bouquet

A single-file, interactive 3D Three.js WebGL stardust bouquet with embedded looped background audio and a timed Secret Santa reveal.

## Features

- **800,000-Particle Three.js Stardust System**: Renders 13 multi-petal Fibonacci roses/peonies (`585,000` flower grains), serrated emerald/teal foliage, baby's breath clusters, a pleated pearl-champagne wrap, a 3D satin bow, stems, and ambient cosmic glitter using custom GLSL shaders.
- **Timed Choreography**:
  - `0.0s – 2.5s`: Stardust nebula swirl
  - `2.0s – 6.5s`: Coalescence into rosebuds and bouquet wrap
  - `6.5s – 11.5s`: Fibonacci petal unfurling
  - `12.0s+`: Calligraphic silver-platinum foil `"For Ritika"` reveal and frosted-rose Secret Santa message card
- **Interactive Camera**: Move the pointer or drag/touch to rotate and tilt the bouquet, with responsive framing for mobile and desktop viewports.
- **Self-Contained Looped Audio**: Embeds the MP3 soundtrack as a Base64 data URI inside `index.html`, attempts immediate looped playback on load, shows a subtle `"Tap anywhere for sound"` hint only if browser autoplay policy blocks unmuted playback, and includes a bottom-right mute/unmute toggle.

## Usage

Open `index.html` directly in any modern browser, or host the repository using **GitHub Pages** (`Settings → Pages → Deploy from a branch: main / (root)`).

## Customization

Edit the `SANTA_CONFIG` object in `index.html`:

```js
const SANTA_CONFIG = {
    prefixText: "For",
    recipientName: "Ritika",
    cardHeader: "✦ FROM YOUR SECRET SANTA ✦",
    message: "These flowers will never fade, just like the good wishes that come with them. Keep smiling and keep blooming!",
    audioSrc: "..." // MP3 path or data:audio/mpeg;base64,... URI
};
```
