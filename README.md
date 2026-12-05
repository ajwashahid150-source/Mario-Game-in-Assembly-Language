# 🍄 SUPER MARIO ENGINE
### 🎮 A 2D Platform Game Built with 16-bit x86 Assembly Language

<p align="center">

**✨ Developed Independently by Ajwa Shahid ✨**

**🏛️ National University of Computer and Emerging Sciences (FAST-NUCES)**

**📚 Department of Computer Science | FAST**

**Course:** EL-2003 – Computer Organization and Assembly Language

</p>

---

## 🌟 About the Project

Welcome to **Super Mario Engine** — a classic Mario-inspired 2D platform game developed using **16-bit x86 NASM Assembly Language**.

This project brings the nostalgic platform gaming experience to life through low-level programming, custom graphics, sprite rendering, keyboard interrupts, game physics and collision detection.

The player controls Mario, explores the level, collects coins, avoids enemies, jumps over obstacles and aims to reach the flag!

---

## 👩‍💻 Developer

<details>
<summary><b>✨ Project Developer</b></summary>

<br>

**Ajwa Shahid**

🎓 BS Computer Science  
🏛️ FAST – National University of Computer and Emerging Sciences  
📍 FAST University, Pakistan

**Project Type:** Individual Semester Project

</details>

---

## 🕹️ Game Controls

| ⌨️ Key | 🎯 Action |
|---|---|
| ⬅️ Left Arrow | Move Mario left |
| ➡️ Right Arrow | Move Mario right |
| ⇧ Left Shift + Arrow | Run faster |
| ␣ Space | Jump |
| P | Pause / Resume |
| Esc | Return to title screen |
| Esc (Title Screen) | Exit game |
| ⬆️ / ⬇️ | Navigate title menu |
| Enter | Select menu option |

### 🧪 Debug Controls

| Key | Function |
|---|---|
| T | Set remaining game time to 5 seconds |
| C | Set coin count to 99 |

---

## ✨ Game Features

- 🍄 Small Mario and Super Mario forms
- 🏃 Walking and running mechanics
- 🦘 Jumping and gravity-based movement
- 🪙 Coin collection and scoring system
- 🧱 Bricks and question blocks
- 🍄 Mushroom power-up
- 🐢 Koopa and Goomba enemies
- 🐚 Koopa shell mechanics
- ❤️ Health and lives management
- ⏳ Countdown timer
- 📷 Camera scrolling
- ⏸️ Pause and resume system
- 🏁 Level completion screen
- 💀 Game Over screen
- 🎨 Custom sprites and tile-based graphics
- ⚡ Keyboard and timer interrupt handling

---

## 🧩 Project Modules

The project is organized into 15 modules:

| # | Module | Description |
|---:|---|---|
| 01 | Program Skeleton | COM structure and clean exit |
| 02 | VGA Graphics | PutPixel and FillRect |
| 03 | Tile Map | Map creation and operations |
| 04 | Sprite System | Sprite drawing and transparency |
| 05 | Frame Buffer | Off-screen rendering |
| 06 | Camera System | Horizontal scrolling |
| 07 | Keyboard Interrupt | Keyboard input handling |
| 08 | Timer Interrupt | Timer-based game updates |
| 09 | Mario Physics | Movement and jumping |
| 10 | Collision Detection | Collision handling |
| 11 | Enemies and Shells | Enemy and shell mechanics |
| 12 | Blocks and Items | Coins, blocks and mushrooms |
| 13 | Score and HUD | Score, health and lives |
| 14 | Game States | Menus and game screens |
| 15 | Game Completion | Win, lose, restart and exit |

---

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| 💻 NASM | 16-bit x86 Assembly programming |
| 🎮 DOSBox 0.74-3+ | DOS environment and game execution |
| 🖥️ VGA Mode 13h | Graphics display |
| ⚙️ BIOS / DOS Interrupts | Low-level system operations |
| 🧠 x86 Registers | Processor-level operations |
| 🎨 Frame Buffer | Off-screen graphics rendering |

---

## ⚙️ System Requirements

- Windows PC
- NASM Assembler
- DOSBox 0.74-3 or compatible version
- `MARIO.ASM` source file

---

## 🚀 How to Build & Run

### 1️⃣ Assemble the Source Code

Open Command Prompt in your project directory:

```bash
nasm -f bin mario.asm -o mario.com
```

### 2️⃣ Launch DOSBox

Mount your project folder:

```dos
mount c C:\YourProjectFolder
```

### 3️⃣ Run the Game

```dos
c:
mario.com
```

🎉 Enjoy playing Super Mario Engine!

---

## 📁 Project Structure

```text
🍄 SUPER-MARIO-ENGINE/
│
├── 📄 MARIO.ASM
├── 🎮 MARIO.COM
├── 📘 README.md
│
└── 📂 Screenshots/
    ├── title-screen.png
    ├── gameplay.png
    ├── pause-screen.png
    └── game-over.png
```

---

## 📸 Game Preview

Add your actual game screenshots here:

| 🏠 Title Screen | 🎮 Gameplay |
|---|---|
| Add title-screen.png | Add gameplay.png |

| ⏸️ Pause Screen | 💀 Game Over |
|---|---|
| Add pause-screen.png | Add game-over.png |

---

## 🎓 Learning Outcomes

Through this individual project, I gained practical experience in:

- 16-bit x86 Assembly Language programming
- CPU registers and memory addressing
- Stack operations and procedures
- VGA graphics and direct video memory access
- String and block instructions
- Hardware interrupts and keyboard handling
- Timer-based game loops
- Fixed-point arithmetic and game physics
- Collision detection and game logic
- Low-level debugging and problem-solving

---

## 🎯 Project Objective

The objective of this project is to demonstrate practical understanding of Computer Organization and Assembly Language concepts by developing an interactive game using low-level programming techniques.

---

## 💖 Acknowledgment

Developed as an individual semester project for **EL-2003 – Computer Organization and Assembly Language** at **FAST-NUCES**.

<br>

**👩‍💻 Developed with dedication by Ajwa Shahid**

**🏛️ FAST – National University of Computer and Emerging Sciences**

---

<p align="center">

### 🍄 THANK YOU FOR VISITING! 🎮

**Keep Coding. Keep Creating. Keep Exploring! 🚀**

</p>
