# 🐦 Flappy Bird Game

<p align="center">
  <img src="Screenshot/screenshot.png" alt="Flappy Bird Game Cover" width="100%">
</p>

<p align="center">
  A Java-based desktop recreation of the classic Flappy Bird arcade game.
  <br>
  Built with Java, featuring animated gameplay, dynamic obstacles, collision detection, and persistent high-score tracking.
</p>

---

## 📌 About the Project

Flappy Bird is a desktop arcade game developed using Java and Object-Oriented Programming principles. The player controls a bird that must navigate through obstacles by repeatedly flapping its wings while avoiding collisions with pipes and the ground.

The game features gravity-based movement, animated sprites, scrolling backgrounds, different obstacle types, sound effects, and score tracking. As the player's score increases, the gameplay becomes more challenging with the introduction of moving obstacles.

## ✨ Features

- **Gravity-Based Physics:** Realistic falling movement with upward acceleration whenever the player flaps.
- **Animated Bird:** Multiple animation states for flying, falling, and collision.
- **Dynamic Pipe Obstacles:** Classic pipes, floating pipes, and vertically moving pipes.
- **Collision Detection:** Rectangle-based collision detection to identify contact between the bird and obstacles.
- **Real-Time Score Tracking:** Automatically awards points when the player successfully passes obstacles.
- **Persistent High Scores:** Saves the best score locally so it remains available across game sessions.
- **Sound Effects:** Audio feedback for flapping, collisions, and scoring.
- **Scrolling Environment:** Moving background and clouds create a continuous gameplay experience.
- **Game State Management:** Separate Ready, Playing, and Game Over states with restart functionality.

## 🕹️ How to Play

### Controls

| Key | Action |
|---|---|
| `SPACE` | Start the game |
| `SPACE` | Make the bird flap during gameplay |
| `SPACE` | Restart after Game Over |
| Close Window | Exit the game |

### Gameplay Rules

1. Press **SPACE** to begin.
2. Tap SPACE repeatedly to keep the bird in the air.
3. Navigate through the gaps between pipes.
4. Avoid hitting pipes or the ground.
5. Earn points by successfully passing obstacles.
6. Try to beat your highest score!

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Core programming language and game logic |
| Java AWT | Window management, graphics, and keyboard input |
| Java Swing | Supporting graphical interface components where used |
| Java Graphics API | Rendering game elements and animations |
| Java Sound API | Playing sound effects using `javax.sound.sampled` |
| Object-Oriented Programming | Organizing game entities and responsibilities |
| Java Collections | Managing game objects and obstacle collections |
| File I/O | Saving and loading the best score |

## 🏗️ Project Architecture

The project is organized into three main packages:

### 1. `com.bird.app`
Contains the application entry point responsible for launching the game.

- `GameApp.java` – Initializes the application.

### 2. `com.bird.main`
Contains the main gameplay components.

- `GameFrame.java` – Manages the game window, game loop, rendering, and input.
- `Bird.java` – Handles bird movement, physics, animation, and collision-related data.
- `Pipe.java` – Represents standard pipe obstacles.
- `MovingPipe.java` – Implements vertically moving pipe obstacles.
- `PipePool.java` – Manages reusable pipe objects.
- `GameElementLayer.java` – Controls gameplay elements, obstacles, and collision checks.
- `GameBackground.java` – Handles the scrolling background.
- `GameForeground.java` – Manages foreground elements and clouds.
- `GameReady.java` – Handles the ready screen.
- `GameScore.java` – Manages current and best scores.
- `Cloud.java` – Represents cloud elements.

### 3. `com.bird.util`
Contains reusable utility classes.

- `Constant.java` – Stores game configuration, dimensions, and resource constants.
- `GameUtil.java` – Provides common game utilities.
- `MusicUtil.java` – Handles sound-effect playback.

## 📂 Project Structure

```text
Flappy-Bird-Game/
│
├── src/
│   └── com/
│       └── bird/
│           ├── app/
│           │   └── GameApp.java
│           │
│           ├── main/
│           │   ├── Bird.java
│           │   ├── Cloud.java
│           │   ├── GameBackground.java
│           │   ├── GameElementLayer.java
│           │   ├── GameForeground.java
│           │   ├── GameFrame.java
│           │   ├── GameReady.java
│           │   ├── GameScore.java
│           │   ├── MovingPipe.java
│           │   ├── Pipe.java
│           │   └── PipePool.java
│           │
│           └── util/
│               ├── Constant.java
│               ├── GameUtil.java
│               └── MusicUtil.java
│
├── resources/
│   ├── img/
│   ├── wav/
│   └── score
│
├── screenshots/
│   └── flappy-bird-cover.png
│
├── FlappyBird.jar
├── MANIFEST.MF
├── build.bat
├── run.bat
├── CHANGELOG.md
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Java Runtime Environment (JRE) or Java Development Kit (JDK).
- Java 8 or a compatible modern Java version.
- A desktop environment capable of running Java GUI applications.

### Option 1: Run the Executable JAR

The easiest way to launch the game is to use the precompiled JAR file.

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

2. Navigate to the project directory:

```bash
cd YOUR_REPOSITORY
```

3. Run the game:

```bash
java -jar FlappyBird.jar
```

You can also double-click `FlappyBird.jar` if Java is configured on your system.

### Option 2: Run Using Source Code

Make sure the JDK is installed and available in your system PATH.

Compile the source files:

```bash
mkdir -p bin
find src -name "*.java" > sources.txt
javac --release 8 -d bin @sources.txt
```

Run the application:

```bash
java -cp bin com.bird.app.GameApp
```

**Note:** Keep the `resources` directory in the project root because the game uses it for images, audio, and score data.

### Windows Build Script

On Windows, you can use the included `build.bat` file to compile the source code and package the executable JAR.

```bash
build.bat
```

To launch the game using the Windows launcher:

```bash
run.bat
```

The `.bat` scripts are designed for Windows. On macOS and Linux, use the terminal commands above.

## 🔊 Audio and Resources

The `resources` directory contains the graphical and audio assets used by the game.

- `resources/img/` – Bird sprites, pipe graphics, backgrounds, clouds, and interface images.
- `resources/wav/` – Sound effects for flying, scoring, and collisions.
- `resources/score` – Stores the player's best score between sessions.

The audio system uses Java's standard `javax.sound.sampled` API.

## 🧠 Core Concepts Implemented

This project demonstrates practical implementation of several programming and game-development concepts:

- Object-Oriented Programming and class-based design.
- Game loops and continuous rendering.
- Keyboard event handling.
- Gravity and velocity-based movement.
- Rectangle-based collision detection.
- Sprite animation and image rendering.
- Dynamic obstacle generation and movement.
- Object pooling for obstacle management.
- File handling and persistent data storage.
- Audio playback and game-state management.

## 🔮 Future Improvements

- Add multiple difficulty levels.
- Introduce additional obstacle patterns and power-ups.
- Add a leaderboard with player names.
- Implement pause and resume functionality.
- Add more visual themes and customization options.
- Introduce online score storage and multiplayer functionality.

## 📜 Version History

For detailed updates and changes across versions, see [CHANGELOG.md](CHANGELOG.md).

## 👨‍💻 Author

**Developed as a Java-based game development project.**

---

<p align="center">
  Made with ❤️ using Java
  <br>
  <strong>Flap. Dodge. Survive. Beat Your High Score!</strong>
</p>
