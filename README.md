# cava

## Overview

Configuration for [cava](https://github.com/karlstav/cava), a console-based audio visualizer, providing an "ember-rising" gradient spectrum (scorched base amber rising to golden-signal peak) driven by PipeWire audio input.

## Design Philosophy

- **PipeWire-native input, not a PulseAudio-compatibility shim.** `method = pipewire` is set directly rather than going through `method = pulse` (PulseAudio compatibility), matching the actual audio server running on this system rather than an emulation layer.
- **Gradient direction encodes intensity, not just decoration.** `blend_direction = 'up'` with 8 gradient stops running from muted Ash Ember (`#766035`) at the base to bright Solar Flare (`#F0B030`) at the peak — bar height and color intensity reinforce each other, so louder frequencies are both taller *and* brighter, doubling the visual signal for volume.
- **`noncurses` output**, avoiding a full ncurses TUI frame in favor of raw ANSI output more compatible with being embedded in a terminal multiplexer pane alongside other tools (kitty, btop) as shown in this ricing's terminal-dashboard style workflows.

## Key Features

- 60 fps rendering with `autosens` enabled (automatic sensitivity adjustment based on recent input level) and `overshoot = 20` for headroom before clipping.
- 8-stop amber gradient (`gradient_color_1` through `_8`) from Solar Flare down through Ash Ember.
- PipeWire audio capture with automatic source selection (`source = auto`).
- Monstercat-style smoothing (`monstercat = 1`) with a high integral-smoothing factor (`77`) for fluid, non-jittery bar movement.
- Stereo output with averaged mono fallback available (`mono_option = average`).

## Configuration Breakdown

| Section | Responsibility | Impact |
|---|---|---|
| `[general]` | Frame rate, auto-sensitivity, overshoot headroom, frequency cutoffs (`50`–`10000` Hz) | Governs overall responsiveness and the audible-frequency range actually visualized |
| `[input]` | Audio backend (`pipewire`) and source selection | Determines what audio stream cava listens to — `auto` picks the default sink monitor |
| `[output]` | Rendering method (`noncurses`), channel mode, orientation | `noncurses` trades ncurses' TUI chrome for simpler ANSI output better suited to being one pane among several |
| `[smoothing]` | Integral smoothing, monstercat effect, wave damping, gravity, noise gate (`ignore`) | Controls how "jumpy" vs. "fluid" the bars appear frame-to-frame |
| `[color]` | 8-stop gradient definition and blend direction | The visual theme itself — every stop is a direct Imperator palette hex value |

## Dependencies

- `cava`
- PipeWire (`pipewire`, `pipewire-pulse` or native PipeWire audio routing) — required for `method = pipewire` to have a source to read from
- A terminal capable of rendering the chosen output method (`noncurses`) cleanly — kitty, as used elsewhere in this ricing, qualifies

## Usage

Deployed to `~/.config/cava/config`. Launched directly as `cava` in a terminal (commonly alongside `btop`/`kitty` in a split, per the ricing's terminal-dashboard usage pattern); reads audio from the default PipeWire sink monitor with no further setup required if PipeWire is already the active audio server.

## Customization

- **Gradient colors**: `gradient_color_1` through `_8` in `[color]` — reorder or replace to change the intensity-to-color mapping.
- **Frequency range**: `lower_cutoff_freq`/`higher_cutoff_freq` in `[general]`.
- **Responsiveness/smoothness**: `[smoothing]`'s `integral`/`monstercat`/`gravity` values — higher `integral` and `gravity` produce calmer, less twitchy bars.
- **Audio source**: `source` in `[input]` — set to a specific PipeWire node name instead of `auto` to visualize a specific application's audio rather than the whole system mix.

## Performance Considerations

- `framerate = 60` is a CPU/smoothness tradeoff — cava recomputes the FFT and redraws at this rate continuously while running; lowering it reduces CPU usage roughly proportionally at the cost of visual fluidity.
- `noncurses` output avoids ncurses' screen-diffing overhead, generally cheaper than full-curses rendering for cava's simple bar-graph output.
- `autosens = 1` continuously adjusts gain rather than using a fixed sensitivity value — negligible additional cost, but means visual amplitude is relative to recent audio levels, not an absolute scale.

## Notes

- `themes/solarized_dark` and `themes/tricolor` are present as alternate theme references but are **not the active configuration** — the live theme is defined inline in `config`'s `[color]` block, not loaded from either of these theme files.
- `readme.md` in this directory is cava's own generic upstream setup guide (from `cybrcore/cybrdots`), not Imperator-specific documentation — it predates and does not describe this repo's actual gradient configuration.
- `method = pipewire` will silently fail to visualize anything if PipeWire is not the active audio server (e.g. on a system still running plain PulseAudio without the PipeWire-Pulse bridge) — check `pipewire --version` and that `pipewire.service`/`pipewire-pulse.service` are active if no bars render.
