# Simulation

A Mac app for 3D engineering studies: open a CAD model, choose materials, hold and push it,
and see how it bends, shakes, heats up, falls, moves or catches the wind.

> **! Approximate engineering prediction, not exact reality.** Not a substitute for physical
> testing, certified software or review by a qualified engineer. Independent verification is
> required for safety-critical parts.

![Simulation](pictures/design-light.png)

## Download

**[Download Simulation.dmg](../../releases/latest)** (about 840 MB) from the Releases page.

You need a Mac with an Apple chip (M1 or newer), macOS 14 or newer, and 3 GB of free space.
No internet connection is needed to use it.

## Install

1. Open **Simulation.dmg** and drag **Simulation** into **Applications**.
2. Double-click Simulation. This version is not yet checked by Apple, so macOS says it cannot
   verify the app. Open **System Settings > Privacy & Security**, scroll down and click
   **Open Anyway**, then enter your Mac password. You only do this once.
3. Make an account with your name, email and a password. It stays on your own Mac; nothing is
   sent anywhere. Save the **recovery code** it shows you: it resets a forgotten password.
4. Follow the short tutorial.

## What's new in 1.1

- New look: light and dark themes with a blue accent, a top bar with projects, save, undo and redo, and tool groups that open as menus.
- Show or hide each part with the eye in the browser.
- Forgot password: a recovery code at sign-up resets it.
- Fixed two crashes when choosing from the details panel.
- A bigger push now shows a bigger bend, and old results say when they are out of date.

![Dark theme](pictures/design-dark.png)

## What it can study

Strength · vibration · sudden buckling · steady and random shaking · wear from repeats (fatigue) ·
slow sagging (creep) · how sure the answer is · moving parts with motors, servos and steppers ·
heat · heat bending · drops and crashes · airflow and wind load · lighter shapes ·
comparing materials and print directions.

Every built-in material value shows where it comes from. When a value is not known, the app
asks you for it instead of guessing.

| | |
|---|---|
| ![Air streams](pictures/air-streams.png) | ![Drop test](pictures/crash.png) |
| ![Heat](pictures/heat.png) | ![Servo](pictures/servo.png) |

## Try it with the test model

The **[Test model](Test%20model)** folder has a small L-bracket
(`Test bracket.step`, and the same shape as `Test bracket.stl`).

1. **Open** the model, click the part in **BROWSER**, and in **DETAILS** choose **Aluminium 6061-T6**.
2. Click the two screw holes in the foot, then **Hold chosen faces still**.
3. Click the hole in the upright, type the push as x 0, y 0, z −200 (newtons, so 200 N down), then **Push chosen faces**.
4. Press **Run**. You should see roughly: weight 41.5 g, largest movement about 0.41 mm,
   peak stress about 124 MPa near the bend, safety factor about 1.9.
   Small differences come from the mesh size.

## Licence

Simulation is closed-source software. Copyright © 2026. All rights reserved; see [LICENSE](LICENSE).

It includes open-source programs, each under its own licence; the full list and texts are inside
the app at `Simulation.app/Contents/Resources/licences`. CalculiX (by G. Dhondt, GPL) is included
as a separate, unchanged program; its source code is at https://www.dhondt.de.
