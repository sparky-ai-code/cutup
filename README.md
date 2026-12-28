# Cut Up

An open island to drive on. You start parked in a car park at sunset and go where you like: a ring highway full of traffic, a town, a mountain pass, a coast road, an old airfield, docks and a skid pad. Nothing ends the drive.

![The highway, the town, the mountain pass and rain](docs/places.jpg)

**[Download the latest installer](https://github.com/sparky-ai-code/cutup/releases/latest)** (`CutUp-setup.exe`, Windows, needs OpenGL 3.3). The installer is not signed, so Windows may show a warning before it runs.

![The car in the garage](docs/cars.jpg)

## Controls

| Keys | Xbox pad | |
|---|---|---|
| W A S D or arrows | left stick, RT, LT | drive; hold the brake at a standstill to reverse |
| Space | X | handbrake |
| C | B | camera behind or inside |
| V | right stick | look back, look around |
| F | D-pad down | garage, when parked in the car park |
| L | D-pad right | play with others on this network |
| M or Tab | Back | big map |
| R | Y | back on the road |
| B | D-pad left | ABS on or off |
| G, then E and Q | D-pad up, then RB and LB | manual gears |
| Esc | Start | menu: weather, time, sound and the rest |
| N, F11 | | sound, full screen |

A hard crash, the sea or landing on the roof puts you back on the nearest road. The best score is kept in `best.txt`, your car and settings in `garage.txt`, both next to the game.

## Playing together

One player presses L and opens a room. Everybody else on the same network presses L, sees the room by name and joins it with Enter. There are no addresses or codes, and up to 8 can play. The host's game decides the traffic, weather and time.

Windows may ask once whether Cut Up may use the network. Allow it for private networks, or others cannot find the room. Nothing leaves the local network. The game uses UDP ports 47820 to 47824.

## Scoring

Points count by themselves on the highway above 100 km/h.

- Passing within 1.45 m scores more, within 0.75 m more again. Passing two cars at once counts double, oncoming cars one and a half times.
- Each near miss raises the multiplier by 0.5, up to x10. It is lost after 7 seconds without one, below 130 km/h, or on a hard knock. A light knock halves it.
- Knocks damage the car, harder ones more. The damage heals after 3 seconds without a knock.
- Leaving the highway or crashing hard ends the run and keeps the score if it is a record.

## Where things come from

The island, sky, cars, cabin and signs are made by code, and every name on a sign, plate or truck is made up. The game is not connected to any car maker.

The sounds are real recordings from Freesound (the high-quality previews, not the original files), cut and joined for the game:

| File | Recording | Author | Licence |
|---|---|---|---|
| `bmw_m4` | [AUDIO M4 WAV](https://freesound.org/people/Andreabarata/sounds/335345/), a BMW M4 | Andreabarata | CC0 |
| `bmw_m3_a` | [BMWM3_02](https://freesound.org/people/ikbenraar/sounds/415275/), a BMW M3 | ikbenraar | CC BY 4.0 |
| `bmw_m3_b` | [BMWM3_01](https://freesound.org/people/ikbenraar/sounds/415276/), a BMW M3 | ikbenraar | CC BY 4.0 |
| `crackle` | [afterfire crackle-tune](https://freesound.org/people/klankbeeld/sounds/873008/), **not a BMW** (a VW) | klankbeeld | CC BY 4.0 |
| `backfire` | [BACKFIRE](https://freesound.org/people/CeebFrack/sounds/105351/), **car not named** | CeebFrack | CC0 |
| `blowoff` | [Turbo Spooling and Blow Off](https://freesound.org/people/EwanPenman11/sounds/659544/), **car not named** | EwanPenman11 | CC0 |
| `rain` | [Slowly Raining Loop](https://freesound.org/people/unfa/sounds/177479/) | unfa | CC0 |
| `rain_on_car` | [Rain on Car Hood](https://freesound.org/people/RoofDog/sounds/79872/) | RoofDog | CC0 |
| `thunder` | [thunder long tail](https://freesound.org/people/elmoustachio/sounds/476738/) | elmoustachio | CC0 |
| `thunder_close` | [Thunder Clap2](https://freesound.org/people/roboroo/sounds/436794/) | roboroo | CC0 |

The recordings under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) were changed: cut into single engine cycles, evened out and mixed. Tyre, wind and other noises are made by the game.
