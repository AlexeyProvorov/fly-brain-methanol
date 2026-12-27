# One odorant, two outcomes: a fly-brain simulation

Why does the same molecule, methanol, attract a fruit fly at 3% and repel it at 15%?
This project follows that question through the adult *Drosophila* brain, spike by spike.

![Simulation frame: two runs, attraction and aversion, at 30 ms](docs/preview.png)

*At 30 ms after onset the attraction channel has recruited 2,222 neurons, the aversion channel 139.*

## What is here

- **[Interactive walk-through](docs/index.html)** (28 steps, English). Open it in a browser, or use the GitHub Pages link of this repository.
- **[Film of the simulation](docs/film_720p.mp4)** (3:51, silent, 720p).

## How it works

- Wiring: the FlyWire connectome, 139,248 neurons and 2,700,429 connections.
- Dynamics: the leaky integrate-and-fire model of Shiu et al. (2024). Each neuron integrates input and fires when its voltage crosses a threshold:
  `tau_m dv/dt = (v0 - v) + g`, `tau_s dg/dt = -g`, spike when `v > v_th`.
- Stimulus: 150 Hz Poisson input to 33 olfactory receptor neurons of one class per run.

## What is measured and what is not

- Spike counts are computed with the published model parameters.
- The model predicts neural activity, not behaviour.
- Behaviour values from Keesey et al. (2025) are read by eye from the published figure (uncertainty about 0.05). They are not the authors' raw data.
- The conclusion that the two odours differ in how fast activity spreads, not in how far it finally reaches, is a hypothesis.

## Papers

- Keesey et al., *Science Advances* 2025, doi:10.1126/sciadv.adi9683
- Shiu et al., *Nature* 2024, doi:10.1038/s41586-024-07763-9
- Dorkenwald et al., *Nature* 2024, doi:10.1038/s41586-024-07558-y

## Credits and licences

See [NOTICE.md](NOTICE.md). Our own code and text: MIT (see LICENSE). Third-party images and data keep their own licences and are credited where they appear.