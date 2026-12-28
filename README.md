# La Jolla & Scripps Pier — Ocean Wave Breaking & Interference Hydrodynamics

**Live Interactive 3D Simulation:** [https://aradu92.github.io/ocean-wave-breaking/](https://aradu92.github.io/ocean-wave-breaking/)

A real-time, physically driven WebGL2 simulation modeled after **La Jolla Shores & Ellen Browning Scripps Memorial Pier (La Jolla, CA)**.

## Features
- **Real Pier Dimensions:** 330 m (1,084 ft) long with the deck 10.2 m (33.5 ft) above MLLW, from [Scripps](https://scripps.ucsd.edu/about/scripps-pier) and [NOAA station 9410230](https://tidesandcurrents.noaa.gov/datums.html?id=9410230). Pier width, piling size and piling spacing are estimates.
- **Wide, Gentle Beach:** A 1:25 beach face, 1:75 surf zone and 1:35 slope beyond, so waves mostly spill and roll in as several lines of whitewater. These slopes were [surveyed at Torrey Pines](https://icce-ojs-tamu.tdl.org/icce/article/download/3497/3177/14871), 4 km north, not at Scripps itself.
- **Tide:** The water level moves between extreme low and high tide. Low tide bares a wide, wet sand flat and the mussel band on the pilings; high tide pushes the swash up toward the bluff.
- **Afternoon Sun Over the Ocean:** The sun's bearing follows from its height, using the dates when it sets in line with the pier.
- **Ellen Browning Scripps Memorial Pier (Left):** Paired cylindrical concrete pilings with mussel/algae tidal splash zones, cantilevered concrete bent caps, twin deck girders, safety railings, coastal lampposts, oceanographic instrument shack, hoist crane, and analytical cast shadows across the beach and breaking surf.
- **One Water Solver Drives Everything:** Swell enters offshore and propagates through a second-order, well-balanced 2D shallow-water solver. The curling lips, foam, spray, swash and wet sand are all read from that solution, not scripted on top of it.
- **Solid Pilings:** Each piling blocks the flow in the solver, so water piles up on the bow side, squeezes between the piles and leaves a sheltered, foamy wake. Run-up on the concrete follows the stagnation head `u²/2g` and switches to the shoreward face during backwash. Spray droplets are ballistic, bounce off the piles and deck, and land back on the water.
- **Tracked Breaking Fronts:** Each swell crest is followed slice by slice. Where its height exceeds about 0.6 of the depth it pitches a lip that falls under gravity, so waves peel, section around the pier and break again on the inner beach.
- **Swash & Retreat:** Waves arrive at the true swell period, in sets with lulls. Uprush is rougher than backwash, water soaks into dry sand, and the retreating sheet thins, strands foam and collides with the next bore.
- **Cross-Swell Interference:** Two refracted swell trains (WNW groundswell $H_1$ + SW cross-swell $H_2$, separated by $\Delta\theta$) superpose in the solver, so constructive sections break earlier and bigger. In *Barrel Day*, a rip channel in the outer bar drains the surf zone.
- **Capillary–Gravity Ripples & Wet-Sand Swash:** Multi-scale ripples obeying $\omega^2 = (gk + \frac{\gamma}{\rho}k^3)\tanh(kh)$, flow-advected cellular lace foam, and mirror-reflective wet sand as backwash retreats.

## Controls
- **Typical Day / Barrel Day:** *Typical Day* is the natural beach described above. *Barrel Day* swaps in a steeper seabed with an outer sandbar and more swell for hollow, plunging waves; that bar is artistic, not surveyed.
- **Desktop:** Drag to orbit, scroll to zoom, right-drag to pan.
- **Mobile:** 1-finger drag to orbit, 2-finger pinch to zoom, tap **Physics** to tune cross-swell interference ($H_1$, $H_2$, $\Delta\theta$), period, tide, slope, wind, and sun angle.
