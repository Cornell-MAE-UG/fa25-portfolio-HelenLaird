---
layout: project
title: Wind Turbine Blade Design
description: Blade Design, Fabrication, and Wind Tunnel Testing
technologies: [Fusion360, Blade Element Theory, XFOIL, Wind Tunnel Testing, Microsoft Office]
image: /assets/images/blade_cad.png
---

## Project Overview

&emsp;&emsp;Our team designed a rotor to get as much power as possible at 5 m/s, the most likely wind speed for the site. The site's wind follows a Weibull distribution (c = 5 m/s, k = 5), and 64% of the time it blows between 4 and 6 m/s. The design had three hard limits: blades no longer than 6 in, rotor speed under 2,000 rpm, and extracted power under 2.0 W. We set a target of peak power at 1,800 rpm, a tip speed ratio of 5.7. The goal was to take blade element theory from earlier labs and turn it into a part we could print and measure. This was a team project with Maggie Huggins and Lilly Varon for MAE 4272.

## Design Process

&emsp;&emsp;We chose the SG6043 airfoil after comparing profiles on AirfoilTools. Its predicted lift-to-drag ratio is 39.7 at an 8.75° angle of attack (XFOIL, Re = 50,000), about 19% better than the NACA 4412 our class had used before. We split the blade into 16 stations from root to tip. At each station we used blade element theory to set the twist so the whole span runs at that best angle of attack. The resulting pitch drops from 60.1° at the root to 1.0° at the tip. We kept a tapered chord from an earlier blade that had already been printed and survived testing, narrowing from 65 mm at the root to 17.4 mm at the tip. The geometry was then modeled in CAD and 3D printed.

## Testing and Results

&emsp;&emsp;We tested the rotor in a wind tunnel at 4, 5 and 6 m/s. Wind speed came from a Pitot-static tube, and an electromagnetic brake loaded the rotor. We swept the brake voltage coarsely and then finely until stall, logging six samples per setting, and computed shaft power (P = τω), power coefficient and tip speed ratio at each point.

![Measured power versus rotor speed at 4, 5 and 6 m/s](/assets/images/power_curves.png)

*Measured power vs. rotor speed at 4, 5 and 6 m/s. Each point is the mean of six samples.*

| Wind speed (m/s) | Peak power (W) | Rotor speed at peak (rpm) | Tip speed ratio at peak | Power coefficient |
| --- | --- | --- | --- | --- |
| 4 | 0.224 | 1,104 | 4.3 | 0.075 |
| 5 | 0.537 | 1,235 | 3.9 | 0.092 |
| 6 | 1.482 | 1,612 | 4.2 | 0.152 |

&emsp;&emsp;The rotor stayed within the length and 2.0 W limits. However, power peaked at a tip speed ratio of about 4, not the 5.7 we designed for. At 5 m/s, running at the 1,800 rpm design speed gave only 0.296 W, about half the peak. Our analysis traced the gap to Reynolds number: the blade actually operates at about 24,000 to 34,000, roughly half the Reynolds number of the airfoil data we designed with. At those lower Reynolds numbers, drag is higher, and that penalizes high tip speeds most. A second iteration would use low-Reynolds airfoil data, design for a tip speed ratio of 4 to 4.5, and size the chord for the SG6043.

## My Contribution

&emsp;&emsp;I built the full CAD model of the blade. I turned our station-by-station twist and chord tables into printable geometry, and I checked dimensions against the design. I also helped with the blade element calculations and co-wrote the wind tunnel test protocol, including the coarse-then-fine brake sweep that resolved the power peak at every wind speed.
