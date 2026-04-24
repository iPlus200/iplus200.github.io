# iPlus200 | Full-Screen Living UI

A 100% Viewport-Height (VH) and 100% Viewport-Width (VW) landing page built for high-impact presence. It utilizes a custom Canvas particle engine to ensure the page remains "alive" at 60fps without CSS bloat.

## 🧬 Architectural Highlights

* **Zero-Scroll Layout**: Designed as a single-view immersive dashboard.
* **Canvas Particle Engine**: A lightweight JavaScript simulation that calculates real-time vector connections between floating nodes.
* **Glitch Typography**: CSS-based jitter animations to give it a high-tech, "unstable" digital energy.
* **HUD Elements**: Static corner-anchored data points to reinforce the "system interface" aesthetic.
* **Adaptive Sizing**: Uses `clamp()` and `resize` listeners to ensure the experience is identical on a 13" MacBook or a 4K monitor.

## 🕹️ Interactions

1.  **Particle Web**: Nodes automatically connect when in proximity.
2.  **Scanline Sweep**: A periodic vertical gradient that mimics old-school CRT data refreshes.
3.  **Crosshair Cursor**: Standard pointer replaced with a precise targeting reticle.

## 🛠️ Configuration

Adjust the `particleCount` variable in the script tag to scale the complexity:
- **Low End**: 50 particles
- **High End**: 250+ particles (Requires higher GPU/CPU overhead)
