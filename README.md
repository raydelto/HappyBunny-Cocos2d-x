# Happy Bunny - Cocos2d-x Game

A Cocos2d-x game project featuring a bunny character that must avoid falling bombs.

## Description

Happy Bunny is a simple arcade-style game built with Cocos2d-x. The player controls a bunny character that must dodge falling bombs. The game features:

- Touch and accelerometer controls
- Physics-based gameplay
- Score tracking
- Pause functionality
- Audio support
- Multiple screen resolutions support

## Prerequisites

Before building this project, you need:

- **Cocos2d-x** framework (included in the `cocos2d/` directory)
- **Android SDK** (for Android builds)
- **Android NDK** (for Android builds)
- **Xcode** (for iOS/Mac builds)
- **Visual Studio** (for Windows builds)

## Setup

### Android

1. Install Android SDK and NDK
2. Create a `local.properties` file in `proj.android/` with your SDK path:
   ```
   sdk.dir=/path/to/your/android/sdk
   ```
3. Build the project using the Cocos2d-x build tools

### iOS/Mac

1. Open the Xcode project in `proj.ios_mac/`
2. Select your target device
3. Build and run

### Windows

1. Open the Visual Studio solution in `proj.win32/`
2. Build and run

## Project Structure

```
├── Classes/              # C++ source code
│   ├── AppDelegate.*     # Application entry point
│   ├── HelloWorldScene.* # Main game scene
│   ├── GameOverScene.*   # Game over screen
│   ├── PauseScene.*      # Pause menu
│   └── JniBridge.*       # JNI bridge for Android
├── Resources/            # Game assets
│   ├── fonts/           # Font files
│   ├── images/          # Graphics (multiple resolutions)
│   └── sounds/          # Audio files
├── proj.android/         # Android project
├── proj.ios_mac/         # iOS and Mac project
├── proj.win32/           # Windows project
└── cocos2d/             # Cocos2d-x framework

```

## Controls

- **Touch**: Move the player by touching and dragging
- **Tap**: Explode bombs by tapping them
- **Accelerometer**: Tilt device to move player (on mobile)
- **Back Button**: Exit game (Android)

## Assets

The game includes multiple resolution assets in `Resources/images/`:
- `high/` - For high-resolution displays
- `mid/` - For medium-resolution displays
- `low/` - For low-resolution displays

## Notes

- The project uses Cocos2d-x physics engine for collision detection
- Audio is implemented using the new AudioEngine API
- The game supports both portrait and landscape orientations
- Build artifacts and binary files are excluded via `.gitignore`

## Building from Source

After cloning this repository:

1. Ensure all prerequisites are installed
2. Create `local.properties` with your Android SDK path (for Android builds)
3. The first build will compile all necessary libraries
4. Prebuilt binaries have been removed - they will be generated during build


## Credits

Built with Cocos2d-x game engine.
