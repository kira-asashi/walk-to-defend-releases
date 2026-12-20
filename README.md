# Walk-to-Defend (WTD)

A 3D step-powered tower defense mobile game built with **Godot 4.7.2** (Mobile renderer, Jolt Physics) and a custom Android Kotlin step-tracking plugin.

## Overview
**Walk-to-Defend (WTD)** is a tower defense mobile game that features a gacha system and an energy system to progress. The energy, however, relies on **IRL steps** to recover.

- **Core Modes:** Anaerobic (Progression), Aerobic (Endless), and HIIT (10:00 Time Survival).
- **Step Economy:** Converts real-world steps into spendable energy (`10,000` wallet cap) with Daily Streaks (`3,000+`), Runner's High (`5,000+`), and Sedentary Fatigue (`2` consecutive days `< 1,500` steps).
- **Daily & Weekly Tasks:** Walk daily for a free Normal Pull and Streak progress, or hit the weekly step goal for a free Weekly Rare Pull.
- **4 UI Themes:** Switch between Dark Theme A, Dark Theme B, Light Theme A, and Light Theme B.

## Download & Install (Android 10+ / Landscape)
1. Go to the **[Releases](https://github.com/kira-asashi/walk-to-defend-releases/releases/latest)** page.
2. Download the latest `.apk` file (`walk-to-defend-v1.0.0.apk`).
3. Open the APK on your Android device (enable **Install from unknown sources** if prompted).
4. Grant **Physical Activity** / **Health Connect** (`READ_STEPS`) permission so your real-world steps sync into the game.

## Step Tracking & Privacy
- **Hybrid Step Tracking:** Uses **Android Health Connect** (`READ_STEPS`, excluding manual entries) when available and permitted, automatically falling back to the device's hardware step counter (`TYPE_STEP_COUNTER`).
- **Local & Non-Commercial:** Step data is read locally on-device solely to power in-game energy and streaks. It is never sold, monetized, or shared with third-party advertisers.

## Credits
- **Game & Development:** Schev
- **Engine & Physics:** Godot 4.7.2 & Jolt Physics
- **Enemies:** Ultimate Platformer Pack by `@Quaternius`
- **Commander:** [Kenney Mini Characters](https://kenney.nl/assets/mini-characters)
- **Crabs:** [3D Crabz](https://sovietshnuckums.itch.io/3d-crabz)
- **Environment / Kit:** Voxel Tower Defense Kit (Free Tier) by `zaddy99999`

---
*Free personal project published exclusively on GitHub with updates and patch notes.*
