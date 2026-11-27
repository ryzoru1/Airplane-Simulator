# Sky Pilot — Airplane Simulator

A lightweight, single-file airplane simulator that runs entirely in the browser. Take off from a runway, navigate procedurally generated terrain, fly through gold rings, and land safely to earn bonus points.

## Play

Open [`airplane-simulator.html`](airplane-simulator.html) in a modern web browser. No installation, build step, or local server is required.

Press **Space**, **Enter**, click, or tap to start.

## Controls

### Keyboard

| Action | Controls |
| --- | --- |
| Pitch | `W` / `S` or `↑` / `↓` (`S` / `↓` raises the nose) |
| Bank / steer | `A` / `D` or `←` / `→` |
| Rudder | `Q` / `E` |
| Throttle up | `Shift` or `X` |
| Throttle down | `Ctrl` or `Z` |
| Wheel brakes | `B` or `Space` |
| Restart | `R` |
| Toggle auto-level | `T` |
| Invert pitch | `I` |
| Mute sound | `M` |

### Touch

- Drag on the left side of the screen to bank and pitch. Dragging down raises the nose.
- Use the slider on the right to control throttle.
- Tap **BRAKE** to apply the wheel brakes.
- Tap the screen to start or restart.

## Gameplay

- Accelerate to about **165 km/h** before rotating for takeoff.
- Fly through gold rings to score **100 points** each.
- Land smoothly for a **250-point** bonus.
- Use the HUD to monitor speed, altitude, height above ground, vertical speed, heading, throttle, score, rings, and best score.
- Watch for **STALL** and **PULL UP** warnings.

## Implementation

The simulator is contained in one HTML file and uses:

- Canvas 2D rendering with a custom perspective projection
- Procedurally generated terrain using layered value noise
- A small Web Audio engine for the engine drone and feedback sounds
- Keyboard, mouse, and touch input
- A simple flight model with stall, ground collision, and landing detection

## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for details.
