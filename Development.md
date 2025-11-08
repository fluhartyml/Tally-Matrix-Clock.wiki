# Development Guide

Complete developer documentation for Tally Matrix Clock.

## Table of Contents

- [Project Overview](#project-overview)
- [Getting Started](#getting-started)
- [Architecture](#architecture)
- [Code Structure](#code-structure)
- [Building & Running](#building--running)
- [Development Workflow](#development-workflow)
- [Contributing](#contributing)
- [Testing](#testing)
- [Deployment](#deployment)

## Project Overview

### Technology Stack

**Platform:**
- tvOS 26 or later
- Apple TV 4K (2nd generation) and Apple TV HD

**Programming Language:**
- Swift 5
- SwiftUI framework

**Development Tools:**
- Xcode 15 or later
- Swift Package Manager (for any future dependencies)

**Frameworks Used:**
- SwiftUI (UI framework)
- Combine (reactive programming, timer management)
- Foundation (date/time handling, user defaults)

### Project Goals

1. **Innovative Time Display**: Present time in a unique, visually engaging way
2. **Privacy First**: Absolute zero data collection
3. **Performance**: Smooth 60fps animations, minimal resource usage
4. **Simplicity**: Clean code, maintainable architecture
5. **Accessibility**: Readable on TV screens, intuitive navigation

### Repository Information

- **GitHub**: [github.com/fluhartyml/Tally-Matrix-Clock](https://github.com/fluhartyml/Tally-Matrix-Clock)
- **License**: GPL v3
- **Language**: Swift
- **Platform**: tvOS

## Getting Started

### Prerequisites

**Required:**
- macOS 14 (Sonoma) or later
- Xcode 15 or later
- Apple TV device or tvOS Simulator
- Apple Developer account (for device testing)

**Recommended:**
- Familiarity with Swift and SwiftUI
- Understanding of tvOS development
- Experience with Combine framework

### Cloning the Repository

```bash
# Clone via HTTPS
git clone https://github.com/fluhartyml/Tally-Matrix-Clock.git

# Or via SSH
git clone git@github.com:fluhartyml/Tally-Matrix-Clock.git

# Navigate to project directory
cd Tally-Matrix-Clock
```

### Opening the Project

```bash
# Open Xcode project
open "Tally Matrix Clock.xcodeproj"
```

Or use Xcode's File > Open and navigate to the project.

### Initial Setup

1. **Open Project in Xcode**
2. **Select Target**: Tally Matrix Clock
3. **Select Simulator**: Choose an Apple TV simulator
4. **Signing**: Configure your development team in Signing & Capabilities
5. **Build**: Cmd+B to verify project builds successfully

### Development Environment

**Xcode Configuration:**
- Scheme: Tally Matrix Clock
- Target: tvOS 26+
- Simulator: Apple TV 4K (any generation)

**Recommended Xcode Settings:**
- Editor: Show Invisibles (spaces/tabs)
- Text Editing: Automatically trim trailing whitespace
- Code Formatting: Default Swift style

## Architecture

### App Architecture

Tally Matrix Clock follows a simple, single-view SwiftUI architecture.

```
Tally_Matrix_ClockApp (App Entry Point)
    └── ContentView (Main Clock Display)
            ├── TallyMatrix1x3 (Hours tens matrix + PM indicator)
            ├── TallyMatrix3x3 (Hours ones matrix)
            ├── TallyMatrix3x3 (Minutes tens matrix)
            ├── TallyMatrix3x3 (Minutes ones matrix)
            └── SettingsView (Settings Panel)
                    └── IntervalButton (Pattern interval selector)
```

### Design Patterns

**MVVM (Model-View-ViewModel):**
- ContentView acts as ViewModel with `@State` properties
- Views are declarative and react to state changes
- No separate model layer needed (simple app)

**Composition:**
- Reusable components (TallyMatrix1x3, TallyMatrix3x3, SquareView)
- Small, focused views
- Easy to test and maintain

**Reactive Programming:**
- Combine framework for timer
- SwiftUI's reactive binding system
- State-driven UI updates

### State Management

**App State:**
All state managed in `ContentView` using SwiftUI `@State`:

- `currentTime: Date` - Current time (updated every second)
- `showSettings: Bool` - Settings panel visibility
- `showBase10: Bool` - Traditional time display toggle
- `use24Hour: Bool` - Time format (12/24 hour)
- `colorScheme: ColorSchemeOption` - Color scheme selection
- `patternInterval: Double` - Pattern change interval in seconds
- `patterns: [Int: Set<Int>]` - Current lit square positions for each matrix
- `colors: [Int: [Color]]` - Current colors for each matrix
- `lastPatternChange: Date` - Timestamp of last pattern update
- `isFocused: Bool` - Focus state for remote control

**Persistence:**
Settings persist via UserDefaults (implicit via `@AppStorage` in future versions, or manual UserDefaults read/write).

### Timer Architecture

**Timer Implementation:**
```swift
let timer = Timer.publish(every: 1, on: .main, in: .common).autoconnect()
```

**Timer Responsibilities:**
1. Update `currentTime` every second
2. Check if pattern change interval has elapsed
3. Trigger pattern regeneration when needed

**Why This Approach:**
- Simple and reliable
- Main thread ensures UI updates
- Combine publisher integrates with SwiftUI
- Automatic cleanup when view disappears

## Code Structure

### File Organization

```
Tally Matrix Clock/
├── Tally_Matrix_ClockApp.swift       # App entry point (@main)
├── ContentView.swift                  # Main clock view + logic
├── Assets.xcassets/                   # Images and icons
│   ├── AccentColor.colorset/
│   └── App Icon & Top Shelf Image.brandassets/
└── Info.plist                         # App configuration (if present)

Tally Matrix ClockTests/
└── Tally_Matrix_ClockTests.swift     # Unit tests

Tally Matrix ClockUITests/
├── Tally_Matrix_ClockUITests.swift   # UI tests
└── Tally_Matrix_ClockUITestsLaunchTests.swift
```

### Main Components

#### Tally_Matrix_ClockApp.swift

**Purpose:** App entry point

```swift
@main
struct Tally_Matrix_ClockApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

**Responsibilities:**
- Define app entry point
- Create root WindowGroup
- Initialize ContentView

#### ContentView.swift

**Purpose:** Main clock display and business logic

**Key Sections:**

1. **State Properties** (lines 12-23)
   - All app state defined here
   - Settings and runtime state
   - Pattern and color storage

2. **Body (View)** (lines 27-88)
   - Main UI layout
   - Black background
   - Four matrix grids
   - Optional traditional time display
   - Settings sheet

3. **Computed Properties** (lines 90-115)
   - Time calculations (displayHour, isPM)
   - Digit extraction (hoursTens, hoursOnes, etc.)
   - Formatted time string

4. **Methods** (lines 117-149)
   - `updatePatterns()`: Regenerate patterns and colors
   - `randomPattern()`: Generate random lit square positions
   - `generateColors()`: Generate colors based on scheme

5. **Subviews** (lines 152-214)
   - `TallyMatrix1x3`: 1×3 vertical matrix
   - `TallyMatrix3x3`: 3×3 matrix
   - `SquareView`: Individual square

6. **Settings** (lines 215-335)
   - `SettingsView`: Settings panel
   - `IntervalButton`: Interval selector button
   - `ColorSchemeOption`: Enum for color schemes

### Component Deep Dive

#### TallyMatrix1x3

**Purpose:** Display 1×3 vertical matrix for hours tens and PM indicator.

```swift
struct TallyMatrix1x3: View {
    let value: Int                    // Digit value (0-2)
    let pattern: Set<Int>            // Which squares to light
    let colors: [Color]              // Color for each square
    var isPMIndicator: Bool = false  // Is this the PM indicator matrix?
    var showPM: Bool = false         // Should PM be shown?

    var body: some View {
        VStack(spacing: 12) {
            ForEach(0..<3, id: \.self) { i in
                let shouldLight: Bool = {
                    if isPMIndicator && i == 2 {
                        return showPM  // Bottom square = PM indicator
                    } else {
                        return pattern.contains(i)
                    }
                }()

                SquareView(isLit: shouldLight, color: colors[i])
                    .frame(width: 80, height: 80)
            }
        }
    }
}
```

**Key Features:**
- Three squares arranged vertically
- Bottom square (index 2) can be PM indicator
- PM indicator doesn't participate in pattern randomization

#### TallyMatrix3x3

**Purpose:** Display 3×3 matrix for all other digits.

```swift
struct TallyMatrix3x3: View {
    let value: Int              // Digit value (0-9)
    let pattern: Set<Int>       // Which squares to light (0-8)
    let colors: [Color]         // Color for each square (9 colors)

    var body: some View {
        VStack(spacing: 12) {
            ForEach(0..<3, id: \.self) { row in
                HStack(spacing: 12) {
                    ForEach(0..<3, id: \.self) { col in
                        let i = row * 3 + col
                        SquareView(isLit: pattern.contains(i), color: colors[i])
                            .frame(width: 80, height: 80)
                    }
                }
            }
        }
    }
}
```

**Key Features:**
- 9 squares in 3×3 grid
- Index mapping: `i = row * 3 + col` (0-8)
- Uniform spacing and sizing

#### SquareView

**Purpose:** Individual square display.

```swift
struct SquareView: View {
    let isLit: Bool
    let color: Color

    var body: some View {
        RoundedRectangle(cornerRadius: 8)
            .fill(isLit ? color : Color(white: 0.08))
            .animation(.easeInOut(duration: 0.5), value: isLit)
    }
}
```

**Key Features:**
- Rounded corners (8pt radius)
- Lit: Full color (red/green/blue)
- Unlit: Dark gray (Color(white: 0.08))
- Smooth animation (0.5s ease-in-out)

#### SettingsView

**Purpose:** Settings configuration panel.

**Features:**
- Modal sheet presentation
- Dark overlay (95% black)
- Scrollable content
- Large, TV-appropriate fonts
- Toggle controls
- Radio button selections
- Button grid for intervals
- Done button

**Layout:**
```
Settings (Title)
├── Show Base-10 Time (Toggle)
├── 24-Hour Clock (Toggle)
├── ─────────────────────── (Divider)
├── Color Scheme (Radio Buttons)
│   ├── Random RGB (Each Square)
│   ├── Matrix Colors (Per Matrix)
│   └── Single Color (All Matrices)
├── ─────────────────────── (Divider)
├── Pattern Change Interval (Button Grid)
│   ├── 5s  ├── 15s  ├── 30s  ├── 60s
└── Done (Button)
```

### Algorithms

#### Random Pattern Generation

**Purpose:** Select random positions for lit squares.

```swift
func randomPattern(for value: Int, totalSquares: Int) -> Set<Int> {
    guard value > 0 else { return [] }
    var pattern = Set<Int>()
    while pattern.count < value {
        pattern.insert(Int.random(in: 0..<totalSquares))
    }
    return pattern
}
```

**How It Works:**
1. If value is 0, return empty set
2. Create empty Set (ensures uniqueness)
3. While set size < value:
   - Generate random index (0 to totalSquares-1)
   - Insert into set (duplicates automatically ignored)
4. Return set of indices

**Complexity:**
- Average: O(n) where n = value
- Worst case: O(n log totalSquares) with many collisions
- In practice: Very fast for small values (0-9)

**Example:**
- Value: 3, Total: 9
- Possible output: {1, 5, 7}
- Squares at indices 1, 5, and 7 will be lit

#### Color Generation

**Purpose:** Generate colors based on selected scheme.

```swift
func generateColors(for matrixIndex: Int, count: Int) -> [Color] {
    let primaryColors: [Color] = [.red, .green, .blue]
    switch colorScheme {
    case .randomRGB:
        return (0..<count).map { _ in primaryColors.randomElement()! }
    case .matrixColors:
        let c = primaryColors.randomElement()!
        return Array(repeating: c, count: count)
    case .singleColor:
        let c = primaryColors.randomElement()!
        return Array(repeating: c, count: count)
    }
}
```

**Schemes:**
- **randomRGB**: Each square gets random color
- **matrixColors**: All squares in matrix share color (but color is still random)
- **singleColor**: All squares across all matrices share color

**Note:** matrixColors and singleColor appear similar in this function but differ in usage:
- matrixColors: Called per matrix, each can get different color
- singleColor: In practice, first matrix's color should be reused for all

**Potential Enhancement:**
For true singleColor implementation, generate one color and reuse across all matrices.

#### Time Calculation

**Purpose:** Extract individual digits from current time.

```swift
var displayHour: Int {
    let hour = Calendar.current.component(.hour, from: currentTime)
    if use24Hour {
        return hour
    } else {
        let hour12 = hour % 12
        return hour12 == 0 ? 12 : hour12
    }
}

var hoursTens: Int { displayHour / 10 }
var hoursOnes: Int { displayHour % 10 }
var minutesTens: Int { Calendar.current.component(.minute, from: currentTime) / 10 }
var minutesOnes: Int { Calendar.current.component(.minute, from: currentTime) % 10 }
```

**Process:**
1. Get hour component from Date
2. Convert to 12-hour if needed (using modulo and special case for 12)
3. Extract tens and ones using division and modulo
4. Same process for minutes

**Edge Cases:**
- 12:00 AM (midnight): hour=0, converted to 12
- 12:00 PM (noon): hour=12, stays as 12
- 00:00 (24-hour): hour=0, displayed as 0

## Building & Running

### Build Configuration

**Debug Build:**
```bash
# Command line
xcodebuild -scheme "Tally Matrix Clock" -configuration Debug -sdk appletvsimulator

# Or in Xcode: Cmd+B
```

**Release Build:**
```bash
# Command line
xcodebuild -scheme "Tally Matrix Clock" -configuration Release -sdk appletvos

# Or in Xcode: Product > Archive
```

### Running on Simulator

1. **Select Simulator**: Choose Apple TV simulator in Xcode toolbar
2. **Run**: Cmd+R or Product > Run
3. **Simulator Controls**: Use simulator remote (Cmd+Shift+H for home, etc.)

**Simulator Tips:**
- Use keyboard arrow keys to simulate remote direction buttons
- Use space bar to simulate select button
- Cmd+Shift+H for home button
- Cmd+K for keyboard toggle

### Running on Device

1. **Connect Apple TV**: Same network as Mac, or USB-C connection
2. **Enable Developer Mode**: Settings > System > Developer
3. **Select Device**: Choose your Apple TV in Xcode toolbar
4. **Run**: Cmd+R

**Device Requirements:**
- Apple TV 4K (2nd gen or later) or Apple TV HD
- tvOS 26 or later
- Developer mode enabled
- Same Wi-Fi network as Mac

### Build Settings

**Key Settings:**
- Deployment Target: tvOS 26.0
- Swift Language Version: Swift 5
- Optimization Level: Debug (-Onone), Release (-O)

**Signing:**
- Automatically manage signing (recommended)
- Development Team: Your Apple Developer team
- Bundle Identifier: com.fluharty.TallyMatrixClock (or your own)

## Development Workflow

### Branching Strategy

**Main Branch:**
- Always stable
- Tagged releases
- Protected branch

**Feature Branches:**
- Branch from main
- Name: `feature/description`
- PR into main when complete

**Hotfix Branches:**
- Branch from main
- Name: `hotfix/description`
- PR into main, tagged as patch release

### Commit Guidelines

**Commit Message Format:**
```
<type>: <description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (no logic change)
- `refactor`: Code refactoring
- `test`: Test additions or changes
- `chore`: Build process or tooling changes

**Examples:**
```
feat: Add custom color picker for matrix squares

fix: PM indicator now correctly shows during noon hour

docs: Update README with new screenshot

refactor: Extract pattern generation into separate function
```

### Code Style

**Swift Style Guide:**
- Follow [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)
- Use SwiftLint (optional but recommended)
- 4 spaces for indentation
- Max line length: 120 characters

**Naming Conventions:**
- Variables: camelCase
- Types: PascalCase
- Constants: camelCase
- Enums: PascalCase

**Example:**
```swift
let currentTime = Date()                    // Variable
struct ContentView: View { }                // Type
let defaultPatternInterval = 60.0          // Constant
enum ColorSchemeOption: String { }         // Enum
```

### Testing Workflow

**Before Committing:**
1. Build succeeds (Cmd+B)
2. No warnings
3. Runs on simulator without crashes
4. UI looks correct
5. Settings persist correctly

**Before Creating PR:**
1. Test on device (if possible)
2. Verify all features work
3. Check performance (smooth animations)
4. Review code changes
5. Update documentation if needed

## Contributing

### How to Contribute

1. **Fork the Repository**
2. **Clone Your Fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Tally-Matrix-Clock.git
   ```
3. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature
   ```
4. **Make Changes**
5. **Commit Changes**
   ```bash
   git commit -m "feat: Add your feature"
   ```
6. **Push to Fork**
   ```bash
   git push origin feature/your-feature
   ```
7. **Create Pull Request** on GitHub

### Pull Request Guidelines

**PR Title:**
- Clear, descriptive title
- Follow commit message format

**PR Description:**
- What changed?
- Why was this change made?
- How was it tested?
- Screenshots (if UI change)
- Related issues (if any)

**PR Checklist:**
- [ ] Code builds without errors
- [ ] Code builds without warnings
- [ ] Tested on simulator
- [ ] Tested on device (if possible)
- [ ] Documentation updated (if needed)
- [ ] Follows code style guidelines
- [ ] No merge conflicts

### Code Review Process

**What Reviewers Look For:**
1. Correctness: Does code work as intended?
2. Style: Follows Swift conventions?
3. Performance: Efficient implementation?
4. Maintainability: Easy to understand and modify?
5. Testing: Adequately tested?

**Response Time:**
- Aim to review PRs within 1-2 weeks
- May vary based on complexity and maintainer availability

### Contribution Ideas

**Feature Enhancements:**
- Custom color palettes
- Seconds display
- Custom pattern intervals
- Themes
- Sound effects (optional)
- Complications (if applicable)

**Code Improvements:**
- Performance optimizations
- Better state management
- Improved animations
- Accessibility features
- Localization

**Documentation:**
- Code comments
- Wiki improvements
- Tutorial videos
- Screenshots

## Testing

### Unit Tests

**Location:** `Tally Matrix ClockTests/Tally_Matrix_ClockTests.swift`

**Current Coverage:**
- Basic test structure in place
- Needs expansion

**Future Test Coverage:**
- `randomPattern()` function (verify count, uniqueness)
- `generateColors()` function (verify scheme logic)
- Time calculation properties (displayHour, digit extraction)
- Edge cases (midnight, noon, hour transitions)

**Example Unit Test:**
```swift
func testRandomPatternGeneratesCorrectCount() {
    let pattern = randomPattern(for: 5, totalSquares: 9)
    XCTAssertEqual(pattern.count, 5)
}

func testRandomPatternGeneratesUniqueIndices() {
    let pattern = randomPattern(for: 5, totalSquares: 9)
    let uniqueCount = Set(pattern).count
    XCTAssertEqual(uniqueCount, 5)
}
```

### UI Tests

**Location:** `Tally Matrix ClockUITests/`

**Current Coverage:**
- Launch tests
- Basic UI presence tests

**Future Test Coverage:**
- Settings panel opens
- Settings toggles work
- Pattern changes occur at intervals
- Traditional time matches matrix time
- Navigation works correctly

**Example UI Test:**
```swift
func testSettingsPanelOpens() {
    let app = XCUIApplication()
    app.launch()

    // Simulate remote direction press
    app.press(XCUIKeyboardKey.upArrow)

    // Verify settings visible
    XCTAssert(app.staticTexts["Settings"].exists)
}
```

### Manual Testing Checklist

**Before Release:**
- [ ] App launches successfully
- [ ] Time displays correctly
- [ ] Time updates every second
- [ ] Patterns change at selected interval
- [ ] Settings panel opens via remote
- [ ] All settings work correctly
- [ ] Settings persist after app restart
- [ ] PM indicator works in 12-hour mode
- [ ] 24-hour format works correctly
- [ ] All color schemes work
- [ ] All pattern intervals work
- [ ] Traditional time display toggles
- [ ] No memory leaks (check Instruments)
- [ ] Smooth 60fps animations
- [ ] Remote navigation responsive

## Deployment

### App Store Submission

**Prerequisites:**
1. Apple Developer Program membership ($99/year)
2. App Store Connect account
3. Bundle identifier registered
4. App icons and metadata ready

**Preparation:**
1. **Update Version Number**
   - In Xcode: Target > General > Version
   - Follow semantic versioning (e.g., 1.0.0)

2. **Create Archive**
   - Product > Archive in Xcode
   - Ensure "Release" configuration
   - Wait for archive to complete

3. **Validate Archive**
   - Window > Organizer
   - Select archive
   - Click "Validate App"
   - Fix any issues

4. **Upload to App Store Connect**
   - Click "Distribute App"
   - Choose "App Store Connect"
   - Follow prompts to upload

**App Store Connect Configuration:**
- App name: Tally Matrix Clock
- Category: Utilities or Entertainment
- Description: Compelling description highlighting unique features
- Keywords: clock, matrix, tvOS, time display, visual
- Screenshots: Required for tvOS (Apple TV screens)
- Privacy policy URL: GitHub link to privacy.md
- Support URL: GitHub link to support.md

**Review Process:**
- Apple reviews app (typically 1-3 days)
- May ask questions or require changes
- Approval notification via email

**Release:**
- Manual release: You control when app goes live
- Automatic release: Goes live immediately after approval

### Version Numbering

**Semantic Versioning (MAJOR.MINOR.PATCH):**

- **MAJOR**: Breaking changes, major new features
- **MINOR**: New features, backward compatible
- **PATCH**: Bug fixes, minor changes

**Examples:**
- 1.0.0: Initial release
- 1.1.0: Add new color scheme option
- 1.1.1: Fix PM indicator bug
- 2.0.0: Complete UI redesign

### Release Checklist

- [ ] Version number updated
- [ ] Build number incremented
- [ ] All tests pass
- [ ] Manual testing complete
- [ ] Documentation updated
- [ ] CHANGELOG.md updated (if exists)
- [ ] GitHub release tagged
- [ ] App Store screenshots current
- [ ] Privacy policy up to date
- [ ] Support documentation current

### Post-Release

**Monitor:**
- App Store reviews
- Crash reports (if analytics added)
- GitHub issues
- User feedback

**Respond:**
- Answer questions
- Fix bugs in patches
- Plan future features
- Thank contributors

---

Build something amazing. Contribute to open source. Share your improvements!

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
