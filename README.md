# MIDI Piano Player

A browser-based 88-key piano that plays back MIDI files, from Practice with Jonny.

- Open or drag in a `.mid` file and press Play (or Space)
- Falling notes, note names over played keys, and a sustain-pedal light (each can be switched off)
- Tempo (25–200%), volume, seek bar, and per-track on/off (handy for hearing one hand at a time)
- Click the keys or play a connected MIDI keyboard (Chrome / Edge)

## Hosting

Everything is in `index.html`; there is no build step. The piano sounds (Salamander Grand Piano samples) and
the Tone.js / @tonejs/midi libraries load from public CDNs, so it needs an internet connection.

To publish with GitHub Pages: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
choose `main` and `/ (root)`, and save. The site appears at `https://<username>.github.io/<repository>/`
after a minute or two.
