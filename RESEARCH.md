# Research behind the presentation

This file collects the research, calculations and decisions behind the Labs 19 & 20 presentation: where the data came from, how each result was worked out, and the physics used to explain it.

## Sources

| Source | What it gave us |
|---|---|
| Lab manual, Lab 19 "Reflection and Refraction" | Equipment list, procedure, data tables 19.1–19.3, standard values |
| Lab manual, Lab 20 "Mirrors and Lenses" | Equipment, procedure, the mirror and lens equations |
| Our Lab 19 data sheet (dated 11/24/26) | Every angle measured in class |
| Our notes from lab | Room setup: dimmed lights, red lights in the back, green laser, small ray table |

### Data decisions

- **Lab 19:** we used our group's data sheet. A second photo in the data folder was from another class, so it wasn't used.
- **Lab 20:** no data was found for our group, so the Lab 20 slides show the method and equations without numbers. The conclusion slide says "Lab 20: image measurements to be added."
- **Unknown fluid** (part of Data Table 19.2 and 19.3): not measured, left blank.

## Lab 19 data

Angles are in degrees, measured from the normal. Each reading was taken turning the table clockwise and counterclockwise, then averaged.

| θᵢ | θᵣ reflection (avg) | θ₂ acrylic (avg) | θ₂ glass (avg) |
|---|---|---|---|
| 10 | 9.75 | 6.5 | 8.25 |
| 20 | 19.75 | 13.5 | 13 |
| 30 | 29.5 | 19.5 | 19.75 |
| 40 | 38.5 | 25.5 | 25.5 |
| 50 | 48.25 | 31.25 | 30.5 |
| 60 | 58.5 | 35 | 34.5 |
| 70 | 68.25 | 39.25 | 37.25 |
| 80 | 77 | 41.5 | 40.5 |

Critical angles: **acrylic 41°**, **glass 46.5°**.

## Calculations

### Law of reflection
- Graphed θᵣ against θᵢ and fit a straight line.
- **Slope = 0.964.** The law predicts θᵣ = θᵢ, so the slope should be 1.
- % error = 3.571%.

### Index of refraction from Snell's law
- Snell's law: n₁ sin θ₁ = n₂ sin θ₂. Air has n₁ = 1, so **sin θ₁ = n sin θ₂**.
- Graphing sin θ₁ against sin θ₂ gives a straight line whose **slope is n**.
- **Acrylic:** n = 1.487 (standard 1.50, 0.882% error).
- **Glass:** n = 1.593 (standard 1.52, 4.832% error).
- Example used on the "Goal of experiment" slide: 30° in, 19.5° inside → n = sin 30° / sin 19.5° = 0.500 / 0.334 = 1.50.

### Index of refraction from the critical angle
- At the critical angle the exiting ray leaves at 90°, so **sin θc = 1 / n**, or n = 1 / sin θc.
- **Acrylic:** n = 1 / sin 41° = 1.524 (1.617% error).
- **Glass:** n = 1 / sin 46.5° = 1.379 (9.303% error).

% error = |measured − standard| / standard × 100.

### Lab 20 equations (no data)
- Mirror and lens equation: **1/f = 1/dₒ + 1/dᵢ**
- Magnification: **M = h/H = dᵢ/dₒ**
- Lenses in contact: **1/f = 1/f₁ + 1/f₂**

## What the results mean

- **Reflection:** the slope is close to 1, so the data supports θᵣ = θᵢ. Readings ran slightly low at large angles (80° in gave 77° out), which lowered the slope.
- **Acrylic:** the two methods agree well (1.487 and 1.524, both within 2% of 1.50). That suggests the measurements were consistent.
- **Glass:** the critical angle result is the furthest off. The exiting ray fades gradually instead of switching off, so it's hard to see exactly where it disappears. With n = 1.52, the critical angle should be about 41°, so ours was probably read a few degrees high. The first refraction reading (10° → 8.25°) is also high and pulls the glass slope up.
- **Sources of error:** reading angles by eye on a degree scale, judging the center of a beam, and lining the lens up exactly on the table's center line.

## Physics background used in the slides

- **Normal:** an imaginary line perpendicular to a surface. All angles are measured from it.
- **Index of refraction (n):** how much a material slows light. n = speed of light in a vacuum ÷ speed in the material. Air ≈ 1.00 (light at almost full speed, about 300,000 km/s). Acrylic ≈ 1.50 (about 200,000 km/s).
- **Refraction:** light entering a slower material bends toward the normal. Leaving into a faster one, it bends away from it.
- **Why a half-round lens:** the ray enters the flat side at the center and bends once. It leaves the curved side straight along a radius, so it doesn't bend a second time, and θ₂ can be read directly on the scale.
- **Critical angle and total internal reflection:** going from lens to air, past θc no light gets out and it all reflects back inside.
- **Slit plate and mask:** cut a wide beam down to one thin ray. A white-light ray box needs them. A laser's beam is already thin, so with a laser they mainly keep the ray narrow and centered.
- **Real images:** a concave mirror or converging lens can focus light onto a screen, making a real, upside-down image. As the object moves toward the focal point, the image moves farther away and gets bigger.

## Real-world connections ("Why it matters" slide)

- **Eyeglasses:** a lens in the glasses combines with the eye's lens (lenses in contact) to move the focus onto the retina.
- **Cameras:** the lens moves until 1/dₒ + 1/dᵢ = 1/f, so the image lands sharp on the sensor.
- **Fiber optics:** light inside the fiber hits the walls past the critical angle, so it stays trapped and travels long distances.

## Drawing details checked against the real lab

- Laser color: green.
- Ray table: smaller than first drawn.
- Room: lights dimmed, red lights in the back, only the laser and red light visible.
- Slit plate and mask: drawn with an open slit so the beam passes through.
- Lab 20 screen: the image appears as a flat 2D picture on the white screen.
