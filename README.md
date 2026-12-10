# Third-Person Controller (Sengoku Basara-style TPS)

A Unity third-person action controller inspired by hack-and-slash games such as
**Sengoku Basara**. It provides smooth character locomotion, a follow camera, and a
melee combat layer with a 3-hit combo, blocking, kicking, and sword equip/unequip.

The movement and camera come from Unity's **Starter Assets** third-person rig, while
the combat behavior (attacks, block, kick, weapon state) is driven by a custom
`PlayerController` script and an Animator state machine.

---

## Features

- Smooth third-person locomotion with acceleration and rotation smoothing
- Walk / sprint with configurable speeds
- Jumping with gravity, coyote-style jump/fall timeouts, and ground detection
- Cinemachine-based follow camera with pitch clamping and collision
- 3-hit melee combo (resets automatically or after a timeout)
- Block stance (hold)
- Kick (hold)
- Sword equip / unequip with on-shoulder and in-hand weapon states
- Footstep and landing audio driven by animation events
- Animation-event hooks (`ActiveWeapon`, `Equipped`, `ResetAttack`) to sync logic with animations

---

## Tech Stack

| Component          | Version / Asset                         |
| ------------------ | --------------------------------------- |
| Unity Editor       | **2021.3.10f1** (LTS)                    |
| Render Pipeline    | Universal Render Pipeline (URP) 12.1.7  |
| Input              | Input System 1.4.4                      |
| Camera             | Cinemachine 2.8.9                       |
| Base controller    | Unity Starter Assets (Third Person)     |
| Character model    | Mixamo "Paladin" character              |

See `Packages/manifest.json` for the full dependency list.

---

## Requirements

- **Unity 2021.3.10f1** (recommended; installed via Unity Hub). Other 2021.3 LTS
  patches will usually work.
- The **Input System** package is enabled. When prompted, let Unity restart the
  editor and enable the new input backend.

---

## Getting Started

1. Clone the repository.
2. Open the project in **Unity Hub** using editor version **2021.3.10f1**.
3. Open the main scene: `Assets/Scenes/SampleScene.unity`
   (or `Assets/StarterAssets/ThirdPersonController/Scenes/Playground.unity` for the
   demo playground).
4. Press **Play**.

> This is a Unity project. Generated folders such as `Library/`, `Temp/`, `Logs/`,
> and `UserSettings/` are intentionally ignored by `.gitignore` and will be
> recreated automatically on first import.

---

## Controls

| Action             | Keyboard / Mouse        | Gamepad              |
| ------------------ | ----------------------- | -------------------- |
| Move               | `W` `A` `S` `D` / Arrows| Left Stick           |
| Look / Camera      | Mouse                   | Right Stick          |
| Sprint             | `Left Shift`            | Left Trigger         |
| Jump               | `Space`                 | South Button (A)     |
| Attack (3-hit combo)| `Left Mouse Button`    | —                    |
| Block (hold)       | `Right Mouse Button`    | —                    |
| Kick (hold)        | `Left Ctrl`             | —                    |
| Equip / Unequip sword | `R`                  | —                    |

The combat inputs (`LMB`, `RMB`, `Left Ctrl`, `R`) are read in `PlayerController.cs`
via the legacy `Input` API and act only while the character is grounded.

---

## Project Structure

```
Assets/
├── Scenes/
│   └── SampleScene.unity            # Main playable scene
├── Scripts/
│   └── PlayerController.cs          # Combat, block, kick, equip/unequip logic
├── MixamoCharacter/                 # Character model, animations, materials
└── StarterAssets/
    ├── InputSystem/                 # StarterAssets.inputactions (Input System bindings)
    ├── ThirdPersonController/
    │   ├── Scripts/
    │   │   ├── ThirdPersonController.cs   # Movement, jump, camera, audio
    │   │   └── BasicRigidBodyPush.cs       # Physically push rigidbodies
    │   ├── Prefabs/                 # Player prefab
    │   └── Scenes/Playground.unity  # Demo playground scene
    ├── Environment/                 # URP demo environment assets
    └── Mobile/                      # On-screen touch controls (optional)
Packages/
ProjectSettings/
```

---

## How It Works

### Movement & Camera — `ThirdPersonController.cs`

Handles ground detection (`SphereCast` against `GroundLayers`), horizontal movement
with acceleration (`SpeedChangeRate`), rotation smoothing (`RotationSmoothTime`),
jumping with gravity and jump/fall timeouts, and camera pitch clamping. Footstep and
landing sounds are triggered from **Animation Events** (`OnFootstep`, `OnLand`).

### Combat — `PlayerController.cs`

- **Attack** — left mouse triggers a 3-hit combo through `Attack1/2/3` Animator
  triggers. The combo index resets on a timeout or after the third hit.
- **Block** — holding right mouse sets the `Block` bool while grounded.
- **Kick** — holding `Left Ctrl` sets the `Kick` bool while grounded.
- **Equip** — pressing `R` sets the `Equip` trigger; animation events call
  `ActiveWeapon()` to swap the sword between the hand and the shoulder, and
  `Equipped()` / `ResetAttack()` to clear the corresponding flag states.

Animation triggers and booleans used by the Animator:

`Grounded`, `Equip`, `Block`, `Kick`, `Attack1`, `Attack2`, `Attack3`.

---

## Animator Notes

The controller expects specific animation states/parameters to exist in the
character's Animator Controller:

- **Bool**: `Grounded`, `Block`, `Kick`
- **Trigger**: `Equip`, `Attack1`, `Attack2`, `Attack3`
- **Animation Events** on the relevant clips: `ActiveWeapon`, `Equipped`,
  `ResetAttack`, `OnFootstep`, `OnLand`

Missing parameters or events will produce warnings or unresponsive combat states.

---

## Repository Hygiene

The bundled `.gitignore` is based on Unity's official GitHub template, extended with:

- Environment / secret files (`.env`, `.env.*`) — never committed
- IDE folders (`.idea/`, `.vscode/`)
- OS files (`Thumbs.db`, `.DS_Store`, `desktop.ini`)
- Local backups (`*.bak`, `*.orig`, `*.log`)

Commit a `.env.example` template instead of a real `.env` if you add any
configuration secrets later.

---

## Credits & License

- Base third-person controller, environment, and input from Unity **Starter Assets**.
- Character model and animations from **Mixamo**.
- Combat layer (`PlayerController.cs`) authored for this project.

Add your preferred license here (e.g. MIT) before distribution.
