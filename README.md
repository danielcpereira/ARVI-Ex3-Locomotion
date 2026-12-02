# Space Course – Teleport Locomotion in VR

Exercise #3 (Locomotion) for Interactive Virtual Environments 2026-27

| Start: the Moon blocks the way | Valid teleport target (blue arc) |
|---|---|
| ![Start](Screenshots/01_Start_Moon.png) | ![Teleport arc](Screenshots/02_Teleport_Arc.png) |

| Between jumps: Earth and Mars | The space cinema (Exercise #2) |
|---|---|
| ![Earth and Mars](Screenshots/03_Platforms.png) | ![Space cinema](Screenshots/04_Space_Cinema.png) |

## What is implemented

A floating course in space. The user starts on a landing pad and has to teleport across the void, from platform to platform, until reaching a space cinema. There is no walking or joystick movement: teleportation is the only way to move.

- **Obstacle world:** the platforms float apart and planets (Moon, Mars, Earth) hang in the gaps. The planets block the teleport arc, so the user has to aim over or around them and choose where to land.
- **Visual feedback:**
  - Blue arc and a ring on the floor: valid target.
  - Red arc: invalid target (a planet, the void or anything that is not a platform).
  - Only platforms are teleportable, so what you can reach is always clear.
- **Orientation:** a sign on the first platform points to the cinema ("Space cinema nearby").
- **Meaningful locomotion:** the course needs four jumps. The first three have a different planet in the way; the last jump, to the cinema, is free.
- **Extension (Exercise #2):** the course ends at the Space Observatory from Exercise #2. There the user selects a planet (Earth, Moon or Mars) and a NASA video plays on the screen.
- Space objects (astronaut, alien, flying saucer, space probe and rocket) float around the cinema, each lit by a soft light.

### The course

| Jump | Obstacle |
|---|---|
| Landing pad → Platform 1 | Moon |
| Platform 1 → Platform 2 | Mars |
| Platform 2 → Platform 3 | Earth |
| Platform 3 → Cinema | none |

## Requirements

- Unity 6000.6.3f1
- Universal Render Pipeline (URP)
- XR Interaction Toolkit 3.6.1
- XR Hands
- OpenXR
- glTFast (`com.unity.cloud.gltfast`), to import the `.glb` models

## How to install and use

### Unity editor

1. Open the project in Unity Hub (Add → Add project from disk).
2. Open `Assets/Scenes/Locomotion.unity`.
3. Press Play. The scene uses the XR Interaction Simulator (press Y to see its controls).

(`Assets/Scenes/Main.unity` is the scene of Exercise #2.)

### Meta Quest

File → Build Profiles → Meta Quest → Build.

## Controls

### Controllers

- Push the thumbstick forward to show the teleport arc.
- Aim at a platform. When the arc is blue, release the thumbstick to teleport.
- Turn with the thumbstick (left or right).
- At the cinema, point the ray at a planet and press the trigger to select it.

### Simulator

- Y: show the simulator controls.
- Tab and [ ] / ]: choose which device is controlled.
- I (thumbstick forward): hold to show the arc, release to teleport.
- T: trigger.

## Project structure

```
Assets/
├── Scenes/
│   ├── Locomotion.unity     Exercise #3 scene
│   └── Main.unity           Exercise #2 scene
├── Scripts/
│   ├── PlanetButton.cs      Planet button states and feedback (Ex. 2)
│   └── VideoScreen.cs       Video playback and console light (Ex. 2)
├── Prefabs/                 Sala (the observatory) and Sign
├── Models/                  Planets (Moon, Mars, Earth)
│   └── Around_Cinema/       Space objects around the cinema
├── Materials/               Materials
├── Textures/                Planet textures, sky and screen render texture
├── Videos/                  NASA videos
├── Settings/                URP and build settings
└── XR/                      OpenXR settings
Screenshots/                 README images
```

## Credits

- **Videos:** NASA, from the NASA Image and Video Library (images.nasa.gov). Public domain under the NASA Media Usage Guidelines.
  - Earth: [nasa.gov](https://images.nasa.gov/details/Earth%20Views%20from%20the%20International%20Space%20Station)
  - Moon – Apollo 11: [nasa.gov](https://images.nasa.gov/details/Apollo_11_moonwalk_montage_720p)
  - Mars: [nasa.gov](https://images.nasa.gov/details/JPL-20231227-M2020f-0001-Perseverance%20Rover%20Zooms%20in%20on%20Ancient%20Mars%20River)
- **Planet textures (observatory console):** [Solar System Scope](https://www.solarsystemscope.com/textures/), based on NASA data, licensed under CC BY 4.0.
- **Click sound:** "Button Pop" from the XR Interaction Toolkit Starter Assets (Unity Technologies).
- **3D models (Moon, Mars, Earth):** by "Poly by Google", from [Poly Pizza](https://poly.pizza), licensed under Creative Commons Attribution (CC BY).
  - Moon: [poly.pizza/m/9OPocAqXM0u](https://poly.pizza/m/9OPocAqXM0u)
  - Mars: [poly.pizza/m/7JzVJ36_nXh](https://poly.pizza/m/7JzVJ36_nXh)
  - Earth: [poly.pizza/m/1I5ip-3VOfv](https://poly.pizza/m/1I5ip-3VOfv)
- **3D models around the cinema:** from [Poly Pizza](https://poly.pizza), licensed under Creative Commons Attribution (CC BY).
  - Alien by Poly by Google: [poly.pizza/m/6FrJ3_CzH8S](https://poly.pizza/m/6FrJ3_CzH8S)
  - Astronaut by Poly by Google: [poly.pizza/m/dLHpzNdygsg](https://poly.pizza/m/dLHpzNdygsg)
  - Flying saucer by Poly by Google: [poly.pizza/m/6hu2h8v78mO](https://poly.pizza/m/6hu2h8v78mO)
  - Space probe by Poly by Google: [poly.pizza/m/fnFCCFiHbQt](https://poly.pizza/m/fnFCCFiHbQt)
  - Rocket Ship by Daniel Melchior: [poly.pizza/m/9dyJn4gp7U8](https://poly.pizza/m/9dyJn4gp7U8)
