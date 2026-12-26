# Finger Tap Game (`fingertapgame`)

A two-player split-screen tap battle game built with Flutter. Two players tap their half of the screen as fast as possible to push their color across the screen and claim victory.

## How to Play

1. Launch the app to open the split-screen start menu (Blue on top, Red on bottom).
2. Either player taps their circular **Start** button to begin a match.
3. Both players rapidly tap their own half of the screen:
   - Each tap expands your area by `30` px, shrinks your opponent's area by `30` px, and adds **5 points** to your score.
4. The first player whose area grows past `screenHeight - 75` px wins the round.
5. On the result screen, view the winner and winning score, then tap **Restart** to return to the start menu.

## Project Structure

```text
fingertapgame/
├── lib/
│   └── main.dart          # Entry point and all game screens (Mainapp, gamepage, resultpage)
├── android/               # Android runner (applicationId: com.example.fingertapgame)
├── ios/                   # iOS runner
├── web/                   # Web runner & PWA manifest
├── analysis_options.yaml  # Dart analyzer & flutter_lints configuration
└── pubspec.yaml           # Package metadata and dependencies
```

### Key Widgets (`lib/main.dart`)

| Widget | Type | Purpose |
| --- | --- | --- |
| `Mainapp` | `StatelessWidget` | Split-screen start screen with **Start** buttons for both sides. |
| `gamepage` | `StatefulWidget` | Active game screen tracking card heights, player scores, and the win condition. |
| `resultpage` | `StatelessWidget` | Displays the winning player (`Player A wins` / `Player B wins`), final score, and **Restart** button. |

## Requirements

- **Flutter SDK** compatible with Dart `^3.14.3`
- **Dependencies**:
  - `flutter`
  - `material_ui: ^1.1.0`
- **Dev Dependencies**:
  - `flutter_test`
  - `flutter_lints: ^6.0.0`

## Getting Started

1. Install dependencies:
   ```bash
   flutter pub get
   ```
2. Run the app on a connected device, emulator, or browser:
   ```bash
   flutter run
   ```
   Or target a specific platform, for example:
   ```bash
   flutter run -d chrome
   ```
3. Run static analysis:
   ```bash
   flutter analyze
   ```

## Platforms

The repository includes project scaffolding for **Android** (Java/Kotlin JVM 17), **iOS**, and **Web**.

## Version

`0.1.0+1`

