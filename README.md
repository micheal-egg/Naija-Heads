# 📱 Naija Heads Up
*A Nigerian-themed party guessing game, built in SwiftUI. Work in progress.*

Naija Heads Up is an iOS game inspired by the classic "Heads Up!", tailored for Nigerian culture. The planned game has players hold the phone to their forehead while friends give clues based on Naija slang, Afrobeats artists, Nollywood stars, foods, and more.

This is a learning project. The navigation and game-start flow are built, and the core gameplay is still to come.

---

## ✅ What's Built

- **Home screen** with category cards (Afrobeats, Naija Slang) using `NavigationStack` and `NavigationLink`
- **Afrobeats screen** with a description and a Start button
- **Game-start flow:** a 3-2-1-GO countdown overlay driven by `@State` and a `Timer`
- **Landscape lock for the game screen:** a UIKit `AppDelegate` (via `UIApplicationDelegateAdaptor`) and an `OrientationManager` that lock the screen to landscape on entry and restore rotation on exit
- **Reusable SwiftUI views:** a shared gradient background and a card component
- **SwiftUI previews** for each screen

## 🚧 Planned (Not Built Yet)

- Clue cards and card rotation
- 60-second timed rounds and scoring
- Correct / Pass controls using tilt detection
- Naija Slang deck (the screen is currently a placeholder)
- More categories: Nollywood, food, locations

---

## 🛠 Tech Stack

- Swift 5 / SwiftUI
- UIKit (for orientation control)
- Xcode, iOS (deployment target set in the project; targets iPhone and iPad)

## 📦 Running It

1. Clone the repo: `git clone https://github.com/micheal-egg/Naija-Heads`
2. Open `NaijaHeads.xcodeproj` in Xcode
3. Choose an iOS simulator and press **Run** (⌘R)

If Xcode reports a deployment-target error, lower the iOS Deployment Target in the project settings to match your Xcode version.

---

## 🧩 Concepts Practiced

- Building screens with SwiftUI and navigating between them
- Using `@State` so the UI updates when data changes
- Repeating timers for the countdown
- Bridging to UIKit to control screen orientation
