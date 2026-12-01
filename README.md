# IIT Paws Park — MSU-IIT Campus Cooperative Puzzle-Platformer (Phase 1)

**IIT Paws Park** is a real-time multiplayer 2D cooperative puzzle-platformer inspired by *Pico Park* and themed around the campus landmarks and resident cats of **Mindanao State University – Iligan Institute of Technology (MSU-IIT)**. Built for **ITE183**, the project pairs an authoritative **Bonezegei Scripting Language (BSL)** WebSocket server with a 60 FPS HTML5 `<canvas>` physics and rendering client.

---

## Core Gameplay Mechanics

* **Cat Head-Stacking:** Cats have solid top-surface collision, allowing teammates to jump onto each other's heads and ride horizontally across gaps or reach elevated campus ledges.
* **Ground-Contact Numbered Push-Blocks:** Heavy blocks display the number of cats required to push them (`1` to `4` depending on connected squad size). Walking against a block on flat ground slides it immediately when enough teammates push in unison.
* **Floor-Button Switches & Retractable Gates/Bridges:** Stepping on pressure buttons retracts color-coded security gates or extends temporary bridges across campus hazards.
* **Calibrated Anti-Cheese Jump Physics:** Single-cat jump apex is tuned below high platform tiers so players cannot bypass puzzles solo—requiring push-blocks, floor switches, or head-stacking teamwork.
* **Spring-Trailing Key & All-Cats Exit Door:** Collecting the Campus Key attaches it to the carrier with smooth damped interpolation. Touching the locked exit door opens it, displaying a live `0 / N` counter that clears the stage once all connected cats gather at the door together.
* **Adaptive Squad Scaling:** Automatically enables solo helper ledges and 1-cat push-blocks when testing alone, then transitions seamlessly to full multi-cat cooperation when 2 to 8 players join.

---

## MSU-IIT Campus Stages (Stations A–E)

The 5 playable stages follow the campus route from the **National Highway Entrance** up to the **MSU-IIT Gymnasium Dome**:

| Stage | Campus Route Landmark | Featured Puzzle Mechanic |
| :--- | :--- | :--- |
| **Station A** | **National Highway Entrance & MSU-IIT Lawn** | Push the numbered block left to reach the **Office of the Chancellor** key, then push it right into the **Lawn Canal** to bridge the path to **Main Library**. |
| **Station B** | **College of Computer Studies & CSM Courtyard** | Ascend **CCS Wing** to press the **CSM Courtyard** floor button, retracting the gate guarding the key near **CSM East Gate**. |
| **Station C** | **Institute Canteen & ETC Old Building Complex** | Combine push-block positioning and cat head-stacking across **KASAMA Plaza** and **ETC Old Building Complex** to reach **CBAA Overlook**. |
| **Station D** | **College of Engineering & Technology Complex** | Ride the moving **COE Tram** over the **Automotive Laboratory Pit** and hold the **Skybridge Switch** to reach **COE Summit**. |
| **Station E** | **MSU-IIT Gymnasium Dome** | Navigate **PRISM Plaza**, **West Bleachers**, and the **Gymnasium Catwalk** switch to unlock the final **MSU-IIT Gymnasium Dome** summit door. |

---

## Playable MSU-IIT Cat Squad

Up to **8 concurrent players** can join a session and customize their cat avatar and nickname:

* **Hikari** & **Yuki** (Chancellor's Lawn)
* **CCS Miming** (College of Computer Studies)
* **CSM Whiskers** (College of Science and Mathematics)
* **COE Tiger** (College of Engineering)
* **CBAA Mocha** (College of Business Administration & Accountancy)
* **CASS Tortie** (College of Arts & Social Sciences)
* **CED Ginger** (College of Education)

---

## Controls

| Action | Keys |
| :--- | :--- |
| **Walk & Push Blocks** | `A` / `D` or `Left` / `Right` Arrow |
| **Jump & Head-Stack** | `W`, `Spacebar`, or `Up` Arrow |
| **Reset Current Stage** | `R` (or click **Reset (R)** in toolbar) |

---

## System Architecture & Project Structure

```text
ITE183_Final_PicoCats/
├── app.bzg             # Authoritative BSL HTTP + WebSocket server (port 8080, /game endpoint)
├── public/
│   └── index.html      # 60 FPS HTML5 Canvas client, AABB & head-stacking physics, UI HUD
├── package.json        # Bonezegei start script and http library dependency
├── .gitignore          # Excludes downloaded lib/ binaries, logs, and local secrets
└── README.md           # Project documentation
```

* **Authoritative Server (`app.bzg`):** Manages connected player slots, stage state (`level`, `crateX/Y`, `switchActive`, `keyHolder`, `atDoorCount`), cooperative push validation, and state snapshots.
* **Client Loop (`public/index.html`):** Runs a delta-time (`dt`) `requestAnimationFrame` loop with circle/AABB terrain resolution, remote player linear interpolation (`lerp`), and 20 Hz input/position synchronization.

---

## Setup & Running Locally

1. Install the Bonezegei `http` dependency:
   ```powershell
   bzg install
   ```
2. Start the game server:
   ```powershell
   bzg run
   ```
3. Play Solo or Multiplayer:
   * Open `http://localhost:8080` in your browser to test solo or jump between Stations A–E using the stage selector.
   * Open `http://localhost:8080` in two or more side-by-side browser windows to test multi-cat head-stacking, cooperative push-blocks, and synchronized door clears.

---

## Phase 2 Roadmap

* **Tethered Rope Mode (*Go Together*):** Elastic spring-tether physics linking all cats so jumps across wide gaps require synchronized squad momentum.
* **Pre-Game Lobby & Stage Voting:** Dedicated waiting room where players claim unique campus cats and vote on stations before starting.
* **Web Audio Sound Effects & Sprite Animations:** Synthesized meow, jump, switch, and key-chime audio feedback alongside multi-frame walking animations.