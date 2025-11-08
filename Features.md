# Features

A comprehensive overview of all features in Tally Matrix Clock.

## Table of Contents

- [Core Features](#core-features)
- [Display Features](#display-features)
- [Customization Options](#customization-options)
- [Visual Effects](#visual-effects)
- [User Interface](#user-interface)
- [Privacy & Security](#privacy--security)
- [Accessibility](#accessibility)
- [Performance](#performance)

## Core Features

### Matrix-Based Time Display

The defining feature of Tally Matrix Clock is its unique time representation system.

**How It Works:**
- Time is displayed through four matrix grids
- Each grid represents one digit of the current time
- The number of illuminated squares equals the digit's value
- Accurate to the second with real-time updates

**Matrix Configuration:**
```
[1×3 vertical]  [3×3]  :  [3×3]  [3×3]
     Hours      Hours  :  Minutes Minutes
    (tens)     (ones)     (tens)   (ones)
```

**Benefits:**
- Intuitive counting system
- Visually engaging
- Teaches numerical awareness
- Serves as conversation starter
- Doubles as ambient art

### Real-Time Clock

Tally Matrix Clock provides accurate timekeeping synchronized with your Apple TV's system time.

**Specifications:**
- Updates every second
- Synchronized with system clock
- No drift or lag
- Automatic timezone handling
- Daylight saving time aware

**Time Sources:**
- Apple TV system time
- Network Time Protocol (NTP) via system
- Manual time settings respected

### Multiple Time Formats

Choose between 12-hour and 24-hour time display formats.

**12-Hour Format:**
- Standard AM/PM display
- Hours range: 1-12
- PM indicator on leftmost matrix (bottom square)
- Default format for most users
- Traditional time display shows "h:mm a" format

**24-Hour Format:**
- Military time display
- Hours range: 0-23
- No PM indicator needed
- First matrix can show 0, 1, or 2
- Traditional time display shows "HH:mm" format

**Switching Between Formats:**
- Toggle in Settings menu
- Change takes effect immediately
- Setting persists across app launches

## Display Features

### Four Matrix Grids

The app displays time using four distinct matrix grids with different layouts and purposes.

#### First Matrix: Hours Tens (1×3 Vertical)

**Layout:**
```
[ ]
[ ]
[ ]
```

**Function:**
- Displays tens place of hours
- Range: 0-2 (24-hour) or 0-1 (12-hour)
- Bottom square serves as PM indicator in 12-hour mode

**Special Behavior:**
- In 12-hour mode, hours 10-12 show 1 lit square (plus PM indicator for 12)
- In 24-hour mode, hours 20-23 show 2 lit squares
- PM indicator doesn't participate in pattern randomization

#### Second Matrix: Hours Ones (3×3)

**Layout:**
```
[ ] [ ] [ ]
[ ] [ ] [ ]
[ ] [ ] [ ]
```

**Function:**
- Displays ones place of hours
- Range: 0-9
- Full 9-square capacity

#### Third Matrix: Minutes Tens (3×3)

**Layout:**
```
[ ] [ ] [ ]
[ ] [ ] [ ]
[ ] [ ] [ ]
```

**Function:**
- Displays tens place of minutes
- Range: 0-5
- Maximum 5 lit squares needed

#### Fourth Matrix: Minutes Ones (3×3)

**Layout:**
```
[ ] [ ] [ ]
[ ] [ ] [ ]
[ ] [ ] [ ]
```

**Function:**
- Displays ones place of minutes
- Range: 0-9
- Full 9-square capacity

### Square Illumination

Individual squares within each matrix can be in one of two states.

**Lit State:**
- Illuminated in red, green, or blue
- Represents counting toward the digit value
- Smooth color transitions
- RGB color selected based on color scheme setting

**Unlit State:**
- Very dark gray (Color(white: 0.08))
- Nearly black but slightly visible
- Provides grid structure even when unlit
- Maintains visual consistency

**Square Properties:**
- Size: 80×80 points
- Corner radius: 8 points (rounded corners)
- Spacing: 12 points between squares
- Smooth animations on state changes

### Traditional Time Overlay

An optional traditional time display helps users learn the matrix system.

**Features:**
- Displayed at bottom center of screen
- Large, readable monospaced font (60pt)
- Semi-transparent (60% opacity)
- Format matches 12/24-hour setting
- Can be toggled on/off in Settings

**Display Formats:**
- 12-hour: "3:42 PM", "11:07 AM"
- 24-hour: "15:42", "09:07"

**Use Cases:**
- Training aid for new users
- Verification during learning phase
- Quick time checks
- Accessibility enhancement

### PM Indicator

In 12-hour mode, the bottom square of the first matrix serves as a PM indicator.

**Behavior:**
- **Lit during PM hours** (12:00 PM - 11:59 PM)
- **Dark during AM hours** (12:00 AM - 11:59 AM)
- Does not animate or randomize
- Always accurately reflects AM/PM status
- Independent of pattern changes

**Special Cases:**
- 12:00 PM (noon): PM indicator lit, 1 square for hour tens
- 12:00 AM (midnight): PM indicator dark, 1 square for hour tens

## Customization Options

### Color Schemes

Three distinct color schemes change how matrices are illuminated.

#### Random RGB (Each Square)

**Description:**
Every individual lit square receives a random color selection.

**Colors Available:**
- Red
- Green
- Blue

**Behavior:**
- Each square independently assigned
- Colors randomize when patterns update
- Maximum visual variety
- Creates chaotic, energetic aesthetic

**Best For:**
- Party or entertainment mode
- Maximum visual interest
- Vibrant, dynamic displays
- Conversation pieces

#### Matrix Colors (Per Matrix)

**Description:**
All squares within each individual matrix share the same color, but different matrices can have different colors.

**Behavior:**
- Random color assigned to each matrix
- All 9 (or 3) squares in that matrix use the same color
- Four matrices can have four different colors
- Colors change when patterns update

**Visual Effect:**
- More organized than Random RGB
- Still provides variety
- Easier to distinguish individual matrices
- Balanced aesthetic

**Best For:**
- Structured visual appeal
- Matrix differentiation
- Moderate visual complexity
- General use

#### Single Color (All Matrices)

**Description:**
All lit squares across all matrices use the same color.

**Behavior:**
- One color selected randomly
- Applied to entire display
- Changes when patterns update
- Minimalist approach

**Visual Effect:**
- Clean, unified look
- Focuses attention on pattern geometry
- Elegant simplicity
- Monochromatic aesthetic

**Best For:**
- Minimalist displays
- Screen saver mode
- Reducing visual distraction
- Meditation or focus environments

### Pattern Change Intervals

Control how frequently the lit squares reorganize their positions.

#### 5 Second Interval

**Characteristics:**
- Very dynamic
- Changes every 5 seconds
- High visual activity
- 720 pattern changes per hour

**Best For:**
- Active viewing
- Entertainment mode
- Visual stimulation
- Meditation with movement
- Demonstrating the app

**Considerations:**
- Most distracting
- Highest visual activity
- May not suit all environments

#### 15 Second Interval

**Characteristics:**
- Moderate dynamics
- Changes every 15 seconds
- Balanced activity level
- 240 pattern changes per hour

**Best For:**
- General use
- Balance of change and stability
- Regular viewing
- Most versatile setting

**Considerations:**
- Good compromise
- Noticeable but not excessive
- Suits most use cases

#### 30 Second Interval

**Characteristics:**
- Subtle changes
- Changes every 30 seconds
- Lower activity level
- 120 pattern changes per hour

**Best For:**
- Background display
- Occasional glances
- Semi-passive viewing
- Calmer environments

**Considerations:**
- Less distracting
- Still provides visual interest
- May be overlooked if not watching

#### 60 Second Interval (Default)

**Characteristics:**
- Calm, minimal changes
- Changes once per minute
- Lowest activity level
- 60 pattern changes per hour

**Best For:**
- Screen saver mode
- Minimal distraction
- Background ambiance
- Meditation or relaxation
- Professional environments

**Considerations:**
- Most subtle
- Easy to ignore
- Maintains accuracy without visual noise
- Recommended for always-on use

### Time Format Toggle

Switch between 12-hour and 24-hour time displays.

**12-Hour Mode:**
- Hours: 1-12
- AM/PM indicator active
- Bottom square of first matrix indicates PM
- Traditional display: "h:mm a" format
- Familiar to most users

**24-Hour Mode:**
- Hours: 0-23
- No AM/PM indicator
- First matrix can show 0-2 lit squares
- Traditional display: "HH:mm" format
- Military time format

**Switching:**
- Instant change via Settings toggle
- Setting persists across launches
- Affects both matrix and traditional displays

### Base-10 Display Toggle

Show or hide the traditional time display overlay.

**Enabled (Default):**
- Traditional time shown at bottom
- Helps learn matrix system
- Quick verification
- Accessibility aid

**Disabled:**
- Pure matrix display only
- Clean, minimalist look
- Tests your matrix reading skills
- Immersive experience

**Use Cases:**
- Training mode: Enabled
- Mastery mode: Disabled
- Screen saver: Your preference
- Accessibility: Enabled

## Visual Effects

### Pattern Animation

Squares smoothly transition between lit and unlit states.

**Animation Properties:**
- Duration: 0.5 seconds
- Easing: ease-in-out
- Smooth color transitions
- Synchronized across matrices

**Behavior:**
- Triggered when digit changes
- Also triggered at pattern interval
- Maintains accurate time display
- Never interrupts timekeeping

### Color Transitions

When patterns update, colors change smoothly.

**Characteristics:**
- Fade between colors
- No jarring transitions
- Coordinated with pattern changes
- Respects selected color scheme

### Random Pattern Generation

Each time patterns update, lit squares are randomly positioned.

**Algorithm:**
- Ensures correct count of lit squares
- Random selection of which squares to light
- No preference for any position
- Even distribution over time

**Example:**
To display the digit "3", the algorithm:
1. Selects 3 random positions from 9 available squares
2. Ensures no duplicates
3. Lights those specific squares
4. Leaves remaining 6 squares unlit

**Result:**
- Same digit, different visual pattern each time
- Maintains accuracy while providing visual variety

### Smooth Time Updates

The clock updates every second with seamless transitions.

**Implementation:**
- Timer-based updates (1-second intervals)
- State management via SwiftUI
- Reactive UI updates
- No visible lag or stutter

**Edge Cases:**
- Minute changes: Multiple matrices update simultaneously
- Hour changes: First and second matrices update together
- Midnight/noon: Full display updates

## User Interface

### Main Clock Display

The primary screen showing the matrix clock.

**Layout:**
- Black background (full screen)
- Centered matrix arrangement
- Optional traditional time at bottom
- Clean, distraction-free design

**Elements:**
- Four matrix grids with spacing
- 120-point gap between hours and minutes (visual separator)
- Bottom text area for traditional time
- Settings accessible via remote commands

### Settings Panel

Modal sheet for configuration accessed via remote controls.

**Appearance:**
- Dark overlay (95% black)
- Centered panel
- Large, TV-appropriate fonts
- tvOS-style controls

**Layout:**
```
Settings (title)
├── Show Base-10 Time (toggle)
├── 24-Hour Clock (toggle)
├── ───────────── (divider)
├── Color Scheme (options)
│   ├── Random RGB (Each Square)
│   ├── Matrix Colors (Per Matrix)
│   └── Single Color (All Matrices)
├── ───────────── (divider)
├── Pattern Change Interval (buttons)
│   ├── 5s  ├── 15s  ├── 30s  ├── 60s
└── Done (button)
```

**Controls:**
- Toggle switches for boolean settings
- Radio buttons for color scheme
- Button grid for interval selection
- Large touch targets for tvOS

### Remote Control Integration

Full support for Apple TV remote navigation.

**Commands:**
- **Any direction button**: Open Settings
- **Play/Pause button**: Open Settings
- **Menu button**: Close Settings (when open)
- **Select button**: Activate controls in Settings
- **Swipe up** (on Settings card): Dismiss Settings

**Focus Management:**
- Clock view maintains focus for command reception
- Settings panel manages internal focus
- Returns focus to clock on dismiss

### Typography

Carefully selected fonts for readability on TV screens.

**Traditional Time Display:**
- Font: System monospaced
- Size: 60 points
- Weight: Thin
- Color: White with 60% opacity
- Design: Monospaced for alignment

**Settings Title:**
- Size: 60 points
- Weight: Bold
- Color: White

**Settings Options:**
- Size: 36 points
- Weight: Regular
- Color: White

**Settings Radio Options:**
- Size: 30 points
- Color: White
- Icon size: 28 points

### Color Palette

Consistent color scheme throughout the app.

**Squares:**
- Lit: Red, Green, or Blue (full intensity)
- Unlit: RGB(20, 20, 20) - very dark gray

**Background:**
- Main display: Pure black
- Settings overlay: Black at 95% opacity

**Text:**
- All text: White
- Opacity varies by context (60-100%)

**Dividers:**
- White at 30% opacity

**Buttons:**
- Selected: Blue
- Unselected: Gray at 30% opacity
- Done button: Blue background

## Privacy & Security

### Zero Data Collection

Tally Matrix Clock collects absolutely no data.

**What We Don't Collect:**
- No personal information
- No usage analytics
- No crash reports
- No device information
- No network activity
- No location data
- No behavioral tracking

**Why:**
- Privacy is a fundamental right
- App doesn't need data to function
- Reduces security risks
- User trust and transparency

### Local Settings Storage

All user preferences stored locally on device.

**Storage Method:**
- UserDefaults (Apple's standard preference system)
- Stored only on your Apple TV
- Never transmitted over network
- Never backed up to cloud (by design)

**Settings Stored:**
- Time format preference (12/24 hour)
- Base-10 display state (on/off)
- Color scheme selection
- Pattern interval selection

**Data Security:**
- Stored in app sandbox
- Only accessible to Tally Matrix Clock
- Deleted when app is uninstalled
- No encryption needed (no sensitive data)

### No Network Connectivity

The app requires no internet connection after installation.

**Network Usage:**
- Download: Required for initial install
- Updates: Required for app updates
- Runtime: Zero network activity

**Benefits:**
- Works offline
- No data transmission
- No server dependencies
- No remote tracking possible

### No Third-Party Services

Complete independence from external services.

**Not Used:**
- Analytics platforms (no Google Analytics, Firebase, etc.)
- Advertising networks
- Social media integrations
- Cloud storage services
- Crash reporting services
- A/B testing platforms

**Result:**
- No third-party access to your device
- No external code running
- No unexpected data leaks
- Maximum privacy protection

## Accessibility

### Visual Accessibility

Features supporting users with visual needs.

**High Contrast:**
- Lit squares: Full color intensity
- Unlit squares: Very dark but visible
- Background: Pure black
- Text: White for maximum contrast

**Large Elements:**
- Squares: 80×80 points each
- Text: 60-point traditional time
- Settings: 36-point labels
- Optimized for TV viewing distance

**Traditional Time Display:**
- Optional permanent time reference
- Large, readable font
- High contrast
- Monospaced for easy reading

### Cognitive Accessibility

Design choices supporting all cognitive abilities.

**Simple Concept:**
- Count lit squares = digit value
- Intuitive counting system
- No complex rules to memorize

**Learning Support:**
- Traditional time overlay available
- Self-paced learning
- No time pressure
- Gradual skill building

**Consistent Behavior:**
- Predictable functionality
- No hidden features
- Clear settings labels
- Logical organization

### Motor Accessibility

Optimized for tvOS remote control.

**Large Touch Targets:**
- Settings accessible with any direction press
- Large buttons in Settings
- Forgiving hit areas
- No precision required

**Simple Navigation:**
- Minimal button presses needed
- No complex gestures
- Standard tvOS patterns
- Accessible to all users

## Performance

### Efficiency

Lightweight app with minimal resource usage.

**CPU Usage:**
- Minimal processing (timer-based updates)
- Efficient SwiftUI rendering
- No background computation
- Low power consumption

**Memory Footprint:**
- Small app size
- Minimal memory usage
- No caching needed
- No memory leaks

**Battery Impact:**
- Negligible (Apple TV plugged in)
- Efficient rendering
- No intensive operations
- Optimized animations

### Smooth Animations

Consistent 60fps performance.

**Animation Performance:**
- Hardware-accelerated rendering
- SwiftUI's optimized animation system
- No dropped frames
- Smooth transitions

**Update Cycle:**
- 1-second timer for time updates
- Only affected matrices redraw
- Efficient state management
- No unnecessary renders

### Responsiveness

Instant response to user input.

**Settings Access:**
- Immediate response to remote button
- Smooth sheet presentation
- No delay or lag

**Settings Changes:**
- Instant application of preferences
- Immediate visual feedback
- Smooth state transitions

### Reliability

Stable, crash-free operation.

**Stability:**
- No known crashes
- Proper error handling
- Tested on multiple tvOS versions
- Continuous operation capability

**Time Accuracy:**
- Synchronized with system clock
- No drift or lag
- Automatic timezone handling
- DST-aware

### App Size

Minimal storage footprint.

**Installation Size:**
- Very small (typical SwiftUI app)
- No large assets
- No bundled databases
- Minimal dependencies

**Runtime Size:**
- Low memory usage
- No caching
- No temporary files
- Clean operation

---

Tally Matrix Clock combines innovative time display with thoughtful design, privacy protection, and performance optimization.

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
