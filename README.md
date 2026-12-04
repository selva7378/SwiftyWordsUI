# SwiftyWords (UIKit) 🧩

An iPad word-puzzle game built completely programmatically with **UIKit** (`loadView()`) and **Auto Layout (`NSLayoutConstraint`)** as part of Paul Hudson's **100 Days of Swift** (Project 8).

SwiftyWords loads bundled puzzle levels (`level1.txt`, `level2.txt`), splits solution words into shuffled letter-group buttons inside a bordered 4×5 grid, tracks answers and live score updates with a Swift `didSet` property observer, penalizes wrong guesses, and advances across levels.

---

## 📱 App Scenarios

<table>
  <tr>
    <td align="center">
      <strong>Level 1 Start &amp; Bordered Grid (Challenge 1)</strong><br />
      <img src="screenshots/start.png" alt="SwiftyWords Start Screen" width="280" />
    </td>
    <td align="center">
      <strong>Active Gameplay &amp; Revealed Solutions</strong><br />
      <img src="screenshots/gameplay.png" alt="SwiftyWords Active Gameplay Screenshot" width="280" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Wrong Guess Alert &amp; Score Deduction (Challenges 2 &amp; 3)</strong><br />
      <img src="screenshots/wrong.png" alt="SwiftyWords Wrong Guess Alert Screenshot" width="280" />
    </td>
    <td align="center">
      <strong>Level Complete Alert</strong><br />
      <img src="screenshots/level-up.png" alt="SwiftyWords Level Complete Alert Screenshot" width="280" />
    </td>
  </tr>
</table>

---

## ✨ Features & Challenges Completed

- **100% Programmatic UIKit Layout (`loadView`)**: Builds `scoreLabel`, `cluesLabel`, `answersLabel`, `currentAnswer`, `SUBMIT` / `CLEAR` buttons, and a 4×5 grid of 20 letter buttons inside `buttonsView` with `translatesAutoresizingMaskIntoConstraints = false`, `layoutMarginsGuide`, and content hugging priorities.
- **Level Loading & String Parsing**: Loads `level\(level).txt` from `Bundle.main`, shuffles lines and letter chunks, and maps clues alongside `"N letters"` placeholders.
- **Live Score Updates (`didSet`)**: Uses a property observer on `score` to automatically sync `scoreLabel.text`.
- **Challenge 1 — Thin Gray Grid Border**:
  - Styled `buttonsView.layer` with `borderWidth = 1` and `borderColor = UIColor.lightGray.cgColor` to visually frame the 4×5 letter button grid.
- **Challenge 2 — Wrong Guess Alert**:
  - Extended `submitTapped(_:)` with an empty-input guard and an `else` branch presenting an `"Incorrect"` `UIAlertController` when the guessed word isn't in `solutions`, automatically resetting the tapped buttons via `clearTapped(_:)`.
- **Challenge 3 — Score Deduction & Reliable Level Progression**:
  - Deducts `score -= 1` on incorrect guesses.
  - Replaced `score % 7 == 0` with `matchedAnswers == solutions.count` (reset in `levelUp(action:)`) so advancing to Level 2 still triggers reliably after score deductions.

---

## 🛠 Tech Stack & Concepts

- **Language:** Swift 5
- **Framework:** UIKit (Programmatic UI — iPad target)
- **Key Concepts:**
  - `loadView()`, `translatesAutoresizingMaskIntoConstraints = false`, and `NSLayoutConstraint.activate`
  - `layoutMarginsGuide` & `setContentHuggingPriority(_:for:)`
  - `CALayer` styling (`borderWidth`, `borderColor`)
  - Swift `didSet` property observers
  - `Bundle.main` resource loading & string manipulation (`components(separatedBy:)`, `replacingOccurrences(of:with:)`, `trimmingCharacters(in:)`)
  - `UIAlertController` level-up & validation alerts

---

## 🚀 Getting Started

### Prerequisites

- macOS with Xcode installed
- iPad Simulator or physical iPad device

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/selva7378/SwiftyWordsUI.git
   cd SwiftyWordsUI
   ```

2. **Open the project in Xcode:**
   ```bash
   open SwiftyWordsUI.xcodeproj
   ```

3. **Run the App:**
   - Select an iPad simulator (e.g., `iPad Pro 13-inch`) or connected iPad in Xcode.
   - Press `Cmd + R` to build and run (`Cmd + Left` / `Cmd + Right` in Simulator to toggle orientation).

---

## 📂 Project Structure

```text
SwiftyWordsUI/
├── SwiftyWordsUI.xcodeproj        # Xcode project configuration (iPad target)
├── SwiftyWordsUI/                 # Source files
│   ├── AppDelegate.swift          # Application process lifecycle delegate
│   ├── SceneDelegate.swift        # Window lifecycle delegate
│   ├── ViewController.swift       # Programmatic UI, gameplay & level logic
│   ├── level1.txt                 # Level 1 clues and letter-chunk solutions
│   ├── level2.txt                 # Level 2 clues and letter-chunk solutions
│   ├── Base.lproj/
│   │   ├── Main.storyboard        # Root ViewController entry point
│   │   └── LaunchScreen.storyboard
│   ├── Assets.xcassets            # App icon & accent color
│   └── Info.plist                 # Scene manifest & bundle configuration
├── screenshots/                   # Gameplay screenshots for documentation
│   ├── start.png
│   ├── gameplay.png
│   ├── wrong.png
│   └── level-up.png
└── README.md                      # Project documentation
```

---

## 👤 Author

- **Selva Ganesh** - [GitHub](https://github.com/selva7378)
