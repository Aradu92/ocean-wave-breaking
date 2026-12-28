# Ocean Wave Breaking & Swash Hydrodynamics

**Live Interactive 3D Simulation:** [https://aradu92.github.io/ocean-wave-breaking/](https://aradu92.github.io/ocean-wave-breaking/)

A real-time, physically driven WebGL2 coastal hydrodynamics simulation modeling shoaling ocean swells, 3D overturning plunging barrels, capillary-gravity ripples, advancing swash, retreating backwash, hydraulic jumps, cellular foam webs, ballistic sea spray, and wet-sand mirror reflections.

## Governing Equations Implemented

### 1. Capillary–Gravity Dispersion Relation (Ripples)
$$\omega^2 = \left(g k + \frac{\gamma}{\rho} k^3\right) \tanh(k h)$$

### 2. Surf Similarity / Iribarren Breaking Criterion
$$\xi_0 = \frac{\tan\beta}{\sqrt{H_0 / L_0}}, \qquad L_0 = \frac{g T^2}{2\pi}$$
Classifies breakers continuously between **Spilling** ($\xi_0 < 0.5$), **Plunging** ($0.5 \le \xi_0 \le 3.3$), and **Surging** ($\xi_0 > 3.3$).

### 3. 2D Nonlinear Shallow-Water (Saint-Venant) Swash & Backwash Solver
$$\frac{\partial h}{\partial t} + \nabla \cdot (h\mathbf{u}) = 0$$
$$\frac{\partial (h\mathbf{u})}{\partial t} + \nabla \cdot \left(h\mathbf{u} \otimes \mathbf{u} + \frac{1}{2}g h^2 \mathbf{I}\right) = -g h \nabla z_b - C_f |\mathbf{u}|\mathbf{u}$$

Solved on a 2D coastal grid using positivity-preserving Audusse hydrostatic reconstruction with Rusanov fluxes and a Flather absorbing–generating seaward wave maker.

### 4. Foam Entrainment, Advection & Decay
$$\frac{\partial \phi}{\partial t} + \mathbf{u} \cdot \nabla \phi = \alpha_{\text{air}}\,\varepsilon_{\text{break}} + D_\phi \nabla^2 \phi - \frac{\phi}{\tau_{\text{decay}}}$$

## Controls
- **Desktop:** Drag to orbit, scroll to zoom, right-drag to pan.
- **Mobile:** 1-finger drag to orbit, 2-finger pinch to zoom, tap **Physics** to adjust parameters.
