## 🌌 Interaction Mechanics

### 1. The Magnetic Particle Field
The background consists of 200 autonomous nodes. Each node possesses a `baseX` and `baseY` (its home coordinates). 
- **Repulsion:** When the mouse enters the `radius` (150px) of a particle, the particle calculates the vector away from the mouse and accelerates.
- **Elastic Return:** Once the mouse leaves the area, the particle uses an easing function to slide back to its original "base" position, creating a rubber-band effect.

### 2. Neural Connection Logic
The `connect()` function runs a nested loop to calculate the proximity of every particle to its neighbors. If they fall within 100px, a stroke is drawn with opacity tied to their distance, simulating a firing neural network.

### 3. HUD System
- **Sidebar Nodes:** Constant CSS flicker animations to simulate data processing.
- **Clock:** A real-time system clock to ground the "live" aspect of the site.
- **Custom Cursor:** Replaces the default OS pointer with a tech-reticle that follows the mouse with slight lag for a "fluid" feel.

## ⚙️ Performance Note
This page renders a complex connection web every frame. If performance stutters on older machines, decrease the `for` loop count in the `init()` function from `200` to `100`.
