# 🏎️ Neural Network Racing — Final-Project Edition

A 2D racing simulation in which a **neural network learns to drive a car** by **evolution** (a genetic
algorithm). Built with **pyglet** and **numpy**.

> **📌 Origin of this project**
> This project was **taken from a public GitHub page** — the open-source
> [**NeuralNetworkRacing** by Tomáš Březina](https://github.com/TomasBrezina/NeuralNetworkRacing) — and we
> then **upgraded it** for our Artificial Neural Network course project, following our instructor's guidance.
> The original idea, track system, graphics and base simulation are his work; everything we added or changed
> is listed below and in detail (with measurements) in [`CHANGES.md`](CHANGES.md).

---

## ✨ What we upgraded

| # | Upgrade | What it does |
|---|---------|--------------|
| 1 | **Real non-linear neural network** | Hidden layers now use an activation (`tanh` by default, also `relu` / `linear`) and every layer has **biases**. In the original, the layers had no activation, so the 6-4-3-2 network collapsed into a single linear layer. |
| 2 | **Crossover + optional elitism** | Children are bred from two good parents (neuron-level crossover) and then mutated. Elitism (keep the best N unchanged) is available but **off by default** — our measurements showed it slowed early learning. |
| 3 | **Score logging + learning-curve plot** | Every generation is written to `logs/run_<time>.csv`; press **G** (or run `plot_scores.py`) to get a learning-curve PNG. |
| 4 | **Human control** | **Drive a car yourself** (race against the AI) and/or **choose the parents** of the next generation yourself. |
| 5 | **Start menu** | Pick your car from a grid, then pick **Manual Driving** or **Self-Driving AI** in a popup. |

Old save files from the original project still load and drive exactly as before.

## 🧠 How it works

```
 6 sensor inputs ──► hidden layers (tanh + bias) ──► 2 outputs (sigmoid)
 (distance sensors + speed)                          (steering, acceleration)
```

1. A population of cars (default **40**), each with its own neural network, drives the track.
2. A car's **score** = number of checkpoints it passed.
3. When the generation ends (all crashed, time out, or you press **Enter**), the best cars become **parents**.
4. The next generation = crossover of parents + random **mutation**. Repeat — the cars get better.

Example learning curve (default settings, 25 generations, run headless):

![Learning curve example](example_logs/example_run_default_settings.png)

## ▶️ How to run

**Requirements:** Python 3.8–3.11 recommended (the project pins `pyglet 1.5.29`, an older release) and `tkinter`
(included with Python on Windows/macOS; on Linux: `sudo apt install python3-tk`).

```bash
# 1. get the code
git clone https://github.com/<your-username>/NeuralNetworkRacing.git
cd NeuralNetworkRacing

# 2. (recommended) virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS / Linux

# 3. install packages
pip install -r requirements.txt

# 4. run
python __main__.py
```

On start you are asked *"Load saved NN?"* — **No** starts from a random network, **Yes** lets you pick a
file from `saves/`. Then choose your car and the play mode.

## 🎮 Controls

| Key | Action |
|-----|--------|
| **Mouse click / ← →** | Select a car (camera follows it) |
| **↑ / ↓** | Jump to the leading car |
| **M** | Drive the selected car yourself / give it back to the AI |
| **↑ ← →** (while driving) | Gas and steering |
| **K** | Parent selection: **AUTO** (top 3) ↔ **YOU** |
| **Space** | Mark / unmark the selected car as a parent (YOU mode) |
| **Enter** | End the generation now and breed from the marked cars |
| **N** | Fast training mode (no rendering) |
| **T** | Generate a new random track |
| **G** | Save the learning-curve plot |
| **S** | Save the current best neural network |
| **P** | Pause |
| **D** / **L** | Debug view (sensors, checkpoints) / car labels |
| **C** | Free camera (drag with the mouse) |
| **+ / −** or mouse wheel | Zoom |
| **F** | Fullscreen |
| **Delete** | End simulation |

## ⚙️ Configuration

**`config.json`** — simulation and evolution settings

| Key | Default | Meaning |
|-----|---------|---------|
| `width`, `height` | 1280, 720 | Window size |
| `friction` | 0.1 | Track friction |
| `render_timestep` | 0.025 | Seconds per frame (0.025 = 40 FPS) |
| `timeout_seconds` | 30 | Maximum time per generation |
| `population` | 40 | Number of cars |
| `mutation_rate` | 0.6 | Mutation strength after each generation |
| `elite_count` | 0 | Best N cars copied unchanged (0 = off) |
| `parents_count` | 3 | Size of the parent pool |
| `crossover_rate` | 0.5 | Probability a child is a cross of two parents |
| `bias_mutation_scale` | 0.3 | Bias mutation step relative to weight mutation |
| `log_folder` | `logs` | Where the CSV logs are written |

**`default_nn_config.json`** — default car and network for new runs (`shape` e.g. `[6, 4, 3, 2]`,
`activation` = `tanh` / `relu` / `linear`; do not change the first and last layer sizes).

## 📊 Plotting a training run

```bash
python plot_scores.py                      # newest log in logs/
python plot_scores.py logs/run_XXXX.csv    # a specific run
python plot_scores.py logs/run_XXXX.csv --show
```

## 📁 Project structure

```
NeuralNetworkRacing/
├── __main__.py            entry point
├── app.py                 window, input, start menu, generation loop
├── core.py                simulation: cars, sensors, checkpoints, tracks
├── neural_network.py      the network (activation, biases, crossover, mutation)
├── evolution.py           selection, elitism, crossover, saving/loading networks
├── training_log.py        CSV logging + learning-curve plot
├── plot_scores.py         command-line plotting
├── graphics.py / tiles.py rendering, HUD, tile-based track generation
├── config.json            simulation + evolution settings
├── default_nn_config.json default network settings
├── saves/                 saved networks (.json)
├── logs/                  generated training logs (ignored by git)
├── example_logs/          an example training run
├── tiles/ graphics/       track tiles, car images, fonts
├── CHANGES.md             everything we changed, with measurements
└── LICENSE                CC BY-NC 4.0
```

## 👥 Team

<!-- Replace with your details -->
- **Names:** _your names here_
- **Course:** Artificial Neural Network — final project
- **Instructor:** _name here_

## 🙏 Credits

- **Original project:** [NeuralNetworkRacing](https://github.com/TomasBrezina/NeuralNetworkRacing) by
  **Tomáš Březina** (2020) — the base simulation, track generation and graphics.
  The author has since remade the idea as a game,
  [AI Learns To Drive](https://store.steampowered.com/app/3312030/AI_Learns_To_Drive/), on Steam.
- **Upgrades in this repository:** our final-project team (see [`CHANGES.md`](CHANGES.md)).

## ⚖️ License

This work is licensed under the
[Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/)
(CC BY-NC 4.0), the same license as the original project. You may share and adapt it **with attribution** and
**for non-commercial use only**. This is a **modified version**; the changes are indicated in
[`CHANGES.md`](CHANGES.md). See [`LICENSE`](LICENSE).

[![CC BY-NC 4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)
