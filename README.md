# La Jolla & Scripps Pier — Ocean Wave Breaking & Interference Hydrodynamics

**Live Interactive 3D Simulation:** [https://aradu92.github.io/ocean-wave-breaking/](https://aradu92.github.io/ocean-wave-breaking/)

A real-time, physically driven WebGL2 simulation modeled after **La Jolla Shores & Ellen Browning Scripps Memorial Pier (La Jolla, CA)**.

## Features
- **Ellen Browning Scripps Memorial Pier (Left):** Paired cylindrical concrete pilings with mussel/algae tidal splash zones, cantilevered concrete bent caps, twin deck girders, safety railings, coastal lampposts, oceanographic instrument shack, hoist crane, and analytical cast shadows across the beach and breaking surf.
- **Physical Wave–Piling Collisions:** Incoming swells and bores physically reflect and diffract around each concrete piling in the 2D shallow-water PDE, generating radiating circular ripples, whitewater foam collars, and vertical 3D ballistic splash plumes.
- **Constructive & Destructive Cross-Swell Interference:** Two independent ocean swell trains (WNW groundswell $H_1$ + SW cross-swell $H_2$ separated by adjustable cross-angle $\Delta\theta$) superpose across the domain—forming constructive A-frame wedges that surge faster and break earlier over the outer sandbar while destructive nodes flatten and slip past unbroken.
- **Offshore Plunging Barrels & La Jolla Coastline:** Outer Scripps sandbar bathymetry triggers hollow curling barrels and crashing whitewater splashes well before shore, framed by Torrey Pines golden sandstone bluffs and the Point La Jolla headland.
- **Capillary–Gravity Ripples & Wet-Sand Swash:** Multi-scale ripples obeying $\omega^2 = (gk + \frac{\gamma}{\rho}k^3)\tanh(kh)$, flow-advected cellular lace foam, and mirror-reflective wet sand as backwash retreats.

## Controls
- **Desktop:** Drag to orbit, scroll to zoom, right-drag to pan.
- **Mobile:** 1-finger drag to orbit, 2-finger pinch to zoom, tap **Physics** to tune cross-swell interference ($H_1$, $H_2$, $\Delta\theta$), period, slope, wind, and sun angle.
