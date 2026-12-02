# Space Course – Teleport Locomotion in VR

Exercise #3 (Locomotion) for Interactive Virtual Environments 2026-27

**Main scene: `Assets/Scenes/Locomotion.unity`** (not `Main`). Open it and press Play.

| | |
|---|---|
| ![Start](Screenshots/01_Start_Moon.png) | ![Teleport arc](Screenshots/02_Teleport_Arc.png) |
| ![Platforms](Screenshots/03_Platforms.png) | ![Space cinema](Screenshots/04_Space_Cinema.png) |

## What it is

A floating course in space. The user starts on a landing pad and teleports from platform to platform across the void until reaching a space cinema. Teleportation is the only way to move.

- **Obstacles:** a planet (Moon, Mars, Earth) hangs in each gap and blocks the teleport arc, so the user has to choose where to aim.
- **Feedback:** the arc is blue with a ring on a valid platform and red when the target is invalid. Only platforms are teleportable.
- **Orientation:** a sign on the first platform points to the cinema.
- **Extension (Exercise #2):** the course ends at the Space Observatory, where the user selects a planet to play a NASA video on the screen.

## How to run

Requires Unity 6000.6.3f1 with URP, XR Interaction Toolkit 3.6.1, XR Hands, OpenXR and glTFast.

1. Open the project in Unity Hub.
2. Open `Assets/Scenes/Locomotion.unity` and press Play. It uses the XR Interaction Simulator (press Y to see its controls).

## Controls

- Push the thumbstick forward to show the teleport arc, aim at a platform and release to teleport.
- Turn with the thumbstick (left or right).
- At the cinema, point the ray at a planet and press the trigger.

## Credits

- **Videos:** NASA Image and Video Library (public domain).
- **Observatory planet textures:** [Solar System Scope](https://www.solarsystemscope.com/textures/), CC BY 4.0.
- **Click sound:** "Button Pop", XR Interaction Toolkit Starter Assets.
- **3D models** from [Poly Pizza](https://poly.pizza), licensed CC BY:
  - By Poly by Google: [Moon](https://poly.pizza/m/9OPocAqXM0u), [Mars](https://poly.pizza/m/7JzVJ36_nXh), [Earth](https://poly.pizza/m/1I5ip-3VOfv), [Alien](https://poly.pizza/m/6FrJ3_CzH8S), [Astronaut](https://poly.pizza/m/dLHpzNdygsg), [Flying saucer](https://poly.pizza/m/6hu2h8v78mO), [Space probe](https://poly.pizza/m/fnFCCFiHbQt)
  - By Daniel Melchior: [Rocket Ship](https://poly.pizza/m/9dyJn4gp7U8)
