# Motion CSR · Web demo

A visual demo of the [Motion CSR](https://github.com/Nitro4CSR/MotionCSR) web interface, the CSR2 drag race optimizer.

**Open it:** https://nitro4csr.github.io/MotionCSR-theme-preview/

It is the app's real interface with eight sample cars (one per tier, a super-rare car with E.C. levels and an EV). Pick a car, press **Optimize**, try **Tweakers Paradise**, and switch between the twelve themes and light/dark mode at the top right.

**It is only a visual showcase.** Nothing is simulated: there is no server behind the page. Each run replays a recorded sample optimization of that car for a few seconds and varies its numbers at random, so every result is made up. The rarity stars and fusion slots are the app's own graphics, loaded from the [main repository](https://github.com/Nitro4CSR/MotionCSR/tree/main/engine/csr2-core/web).

The page is a single `index.html` built from the app's web interface plus a small stand-in for its server (`demo-data.json` and `sims/` hold the recorded runs). It is served by GitHub Pages from the `main` branch.

Motion CSR is an independent fan project. It is not affiliated with, endorsed by or connected to NaturalMotion, Zynga or CSR Racing 2.
