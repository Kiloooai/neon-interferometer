# Neon Interferometer

Interactive Michelson interferometer visualizer — see fringe patterns created by recombining two beams with different path lengths.

In a Michelson interferometer, a beam splitter divides light into two arms; mirrors reflect back; the recombined beams interfere. Changing arm lengths (or wavelength) shifts the fringe pattern. This simulation shows the interference fringes on a screen as you adjust arm lengths, wavelength, and an additional path mismatch.

Controls:
- **Arm A / Arm B** — lengths of the two arms (in pixel units)
- **Wavelength λ** — color-scale parameter (visual only)
- **Mismatch (ΔL)** — extra path difference added to arm B
- **Glow** — neon bloom
- **Color mode** — three neon palettes
- **Reset** — restore defaults
- **Animate mismatch** — increment mismatch by 10 px (watch fringes sweep)
- **Pause/Resume**

Stats display current path difference and estimated fringe count.

---

Built with vanilla HTML/CSS/JS — Canvas 2D two-beam interference visualization.

Live demo: https://kiloooai.github.io/neon-interferometer/
