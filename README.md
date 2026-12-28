# La Jolla & Scripps Pier — Ocean Wave Breaking & Interference Hydrodynamics

**Live Interactive 3D Simulation:** [https://aradu92.github.io/ocean-wave-breaking/](https://aradu92.github.io/ocean-wave-breaking/)

A real-time, physically driven WebGL2 simulation modeled after **La Jolla Shores & Ellen Browning Scripps Memorial Pier (La Jolla, CA)**.

## Features
- **Real Pier Dimensions:** 330 m (1,084 ft) long, as [published by Scripps](https://scripps.ucsd.edu/about/scripps-pier). Measured from the 2014 USGS lidar survey: position and bearing (288.55°), 30 ft between bents, deck width (7.2 m) and height (9.05 m above mean sea level), the wider end platform with its pump house, boat hoist, huts and masts. Pile size (24 in), pile spacing across the pier, railings, flume, stairs and colours are scaled or copied from photographs. The lidar scan covers the seaward 140 m; closer to land the deck is assumed level and the 30 ft spacing carried on. Piles under the pump house, lamps and parked boats are placed approximately.
- **Surveyed Beach:** A 1:26 beach face, a flat low-tide terrace and about 1:30 beyond, matched to the USGS/NOAA topobathymetric model beside the pier. That survey shows no sandbar there.
- **Sets & Lulls:** Each swell is a narrow band of wave periods drifting in and out of step, so runs of big waves alternate with quiet spells. Swell height is the significant height, as buoys report it: the average of the biggest third. *Live Now* takes the band from the Torrey Pines buoy's latest measured spectrum; otherwise a typical width is used. The rhythm is statistically right, but the timing of each set is not a forecast. The *Sets & Lulls* slider goes from even waves to natural, and the telemetry panel counts down to the next set.
- **Submarine Canyons:** Swell is bent, focused and blocked by the real La Jolla and Scripps canyons before it reaches the beach. Rays were traced back from each stretch of coast over the surveyed seabed for 7 periods and 17 directions, then smoothed for diffraction. Black's Beach comes out bigger, the shore behind the canyon head smaller, and La Jolla Point shelters the pier from the south. Untick *Submarine Canyons* to compare. Ray tracing is an approximation and is least certain for periods above about 14 s.
- **Real Land:** Bluffs, hills and headland from the same survey, and Scripps campus buildings from OpenStreetMap footprints. Building heights and finishes are partly estimated.
- **Local Life:** Pelicans in single file, surfers who wait outside the break and ride the simulated waves, kelp at the high-tide line, barnacles and mussels at fixed heights on the pilings, and a marine layer.
- **Night:** Dusk and dawn fade in as the sun crosses the horizon. After dark there are stars, pier lamps and windows, and the moon with its real position and phase in *Live Now*. Moonlight is brightened so the waves stay visible, the moon is drawn larger than life, and the stars and lamp positions are not surveyed.
- **Live Now:** Loads the current tide and wind at the pier, plus offshore swell and the marine layer, and puts the sun and moon where they are right now. Tapping it contacts NOAA, the National Weather Service, CDIP (Scripps) and Open-Meteo from your browser; nothing is requested before that.
- **Tide:** The water level moves between extreme low and high tide. Low tide bares a wide, wet sand flat and the mussel band on the pilings; high tide pushes the swash up toward the bluff.
- **Afternoon Sun Over the Ocean:** The sun's bearing follows from its height, using the dates when it sets in line with the pier.
- **Ellen Browning Scripps Memorial Pier (Left):** Square, chamfered concrete piles with barnacle and mussel bands, tapered bent caps, timber rails, seawater flume, land gate, end platform, and cast shadows across the beach and breaking surf.
- **One Water Solver Drives Everything:** Swell enters offshore and propagates through a second-order, well-balanced 2D shallow-water solver. The curling lips, foam, spray, swash and wet sand are all read from that solution, not scripted on top of it.
- **Solid Pilings:** Each piling blocks the flow in the solver, so water piles up on the bow side, squeezes between the piles and leaves a sheltered, foamy wake. Run-up on the concrete follows the stagnation head `u²/2g` and switches to the shoreward face during backwash. Spray droplets are ballistic, bounce off the piles and deck, and land back on the water.
- **Tracked Breaking Fronts:** Each swell crest is followed slice by slice. Where its height exceeds about 0.6 of the depth it pitches a lip that falls under gravity, so waves peel, section around the pier and break again on the inner beach.
- **Swash & Retreat:** Waves arrive at the true swell period. Uprush is rougher than backwash, water soaks into dry sand, and the retreating sheet thins, strands foam and collides with the next bore.
- **Cross-Swell Interference:** Two refracted swell trains (WNW groundswell $H_1$ + SW cross-swell $H_2$, separated by $\Delta\theta$) superpose in the solver, so constructive sections break earlier and bigger. In *Barrel Day*, a rip channel in the outer bar drains the surf zone.
- **Capillary–Gravity Ripples & Wet-Sand Swash:** Multi-scale ripples obeying $\omega^2 = (gk + \frac{\gamma}{\rho}k^3)\tanh(kh)$, flow-advected cellular lace foam, and mirror-reflective wet sand as backwash retreats.

## Controls
- **Typical Day / Barrel Day / Live Now:** *Typical Day* is the natural beach described above. *Barrel Day* swaps in a steeper seabed with an outer sandbar and more swell for hollow, plunging waves; that bar is artistic, not surveyed. *Live Now* follows current conditions, refreshed every 10 minutes, until you change a setting.
- **Desktop:** Drag to orbit, scroll to zoom, right-drag to pan.
- **Mobile:** 1-finger drag to orbit, 2-finger pinch to zoom, tap **Physics** to tune cross-swell interference ($H_1$, $H_2$, $\Delta\theta$), period, direction, sets, tide, slope, wind, sun angle and marine layer.

## Data Sources
- Seabed and land: [USGS/NOAA CoNED topobathymetric model, Southern California](https://noaa-nos-coastal-lidar-pds.s3.amazonaws.com/dem/CA_Southern_CoNED_DEM_2016_8658/CA_Southern_CoNED_DEM_2016_m8658_EPSG-26911.vrt) (2016)
- Pier: [USGS 3DEP lidar, San Diego 2014](https://registry.opendata.aws/usgs-lidar/), checked against photographs from [Cool San Diego Sights](https://coolsandiegosights.com/2022/12/10/walking-to-the-end-of-amazing-scripps-pier/), [Wikipedia](https://en.wikipedia.org/wiki/Scripps_Pier) and the [Scripps Shore Stations Program](https://shorestations.ucsd.edu)
- Buildings: [Overture Maps](https://overturemaps.org), © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL) and Microsoft
- Live tide and wind: [NOAA station 9410230](https://tidesandcurrents.noaa.gov/stationhome.html?id=9410230), at the end of the pier
- Live swell: [CDIP](https://cdip.ucsd.edu) Torrey Pines Outer buoy, including its wave spectrum, and the [Open-Meteo](https://open-meteo.com) marine forecast (CC BY 4.0)
- Live marine layer: [National Weather Service](https://www.weather.gov/documentation/services-web-api) cloud and visibility readings at Miramar and San Diego airports, 11 and 16 km from the pier
