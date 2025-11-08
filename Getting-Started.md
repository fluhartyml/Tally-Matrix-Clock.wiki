# Getting Started with Tally Matrix Clock

This guide will walk you through installing, launching, and configuring Tally Matrix Clock on your Apple TV.

## Table of Contents

- [Installation](#installation)
- [First Launch](#first-launch)
- [Understanding the Display](#understanding-the-display)
- [Basic Navigation](#basic-navigation)
- [Initial Configuration](#initial-configuration)
- [Learning to Read the Matrix](#learning-to-read-the-matrix)
- [Next Steps](#next-steps)

## Installation

### System Requirements

Before installing, ensure your Apple TV meets these requirements:

- **Apple TV Models**:
  - Apple TV 4K (2nd generation or later)
  - Apple TV HD
- **Operating System**: tvOS 26 or later
- **Storage**: Minimal (app is lightweight)
- **Internet**: Required for initial download only

### Download from App Store

1. Navigate to the **App Store** on your Apple TV
2. Use the search function
3. Type **"Tally Matrix Clock"**
4. Select the app from search results
5. Click **Get** or **Download**
6. Wait for installation to complete
7. The app icon will appear on your Home screen

### Alternative: TestFlight Beta

If you're interested in testing beta versions:

1. Install TestFlight on your Apple TV
2. Contact the developer for beta access
3. Follow the TestFlight invitation link
4. Download the beta version

Note: Beta versions may contain experimental features and potential bugs.

## First Launch

### Launching the App

1. Locate the **Tally Matrix Clock** icon on your Apple TV Home screen
2. Click to launch
3. The app will open immediately to the clock display
4. No account creation or login required

### What You'll See

Upon first launch, you'll see:

- **Black background**: Provides contrast for illuminated squares
- **Four matrix grids**: Displaying the current time
- **Colored squares**: Lit in red, green, or blue
- **Traditional time display**: Shown at the bottom (default: enabled)
- **Smooth animations**: As the pattern reorganizes

The clock will be fully functional immediately, using default settings optimized for first-time users.

## Understanding the Display

### Matrix Layout

The display consists of four matrix grids arranged horizontally:

```
[1×3]  [3×3]  :  [3×3]  [3×3]
Hours(10s)  Hours(1s)  :  Minutes(10s)  Minutes(1s)
```

### Matrix Grid Composition

**First Matrix (1×3 vertical grid)**:
- Represents the tens place of hours (0-2)
- In 12-hour mode, the bottom square serves as PM indicator
- In 24-hour mode, can show 0, 1, or 2

**Second Matrix (3×3 grid)**:
- Represents the ones place of hours (0-9)

**Third Matrix (3×3 grid)**:
- Represents the tens place of minutes (0-5)

**Fourth Matrix (3×3 grid)**:
- Represents the ones place of minutes (0-9)

### How to Read It

Count the number of lit squares in each matrix:

**Example 1: 3:42 PM (12-hour mode)**
- First matrix: 0 lit squares (except bottom square for PM)
- Second matrix: 3 lit squares = 3
- Third matrix: 4 lit squares = 4
- Fourth matrix: 2 lit squares = 2
- Result: **3:42 PM**

**Example 2: 18:07 (24-hour mode)**
- First matrix: 1 lit square = 1
- Second matrix: 8 lit squares = 8
- Third matrix: 0 lit squares = 0
- Fourth matrix: 7 lit squares = 7
- Result: **18:07**

**Example 3: 12:00 AM (12-hour mode)**
- First matrix: 1 lit square (no PM indicator)
- Second matrix: 2 lit squares = 2
- Third matrix: 0 lit squares = 0
- Fourth matrix: 0 lit squares = 0
- Result: **12:00 AM**

### The PM Indicator

In 12-hour mode, the bottom square of the leftmost 1×3 matrix has a special function:

- **Lit**: Time is PM (12:00 PM to 11:59 PM)
- **Dark**: Time is AM (12:00 AM to 11:59 AM)

This square does not participate in pattern randomization and always accurately reflects AM/PM status.

## Basic Navigation

### Opening Settings

To access the Settings menu, use your Apple TV remote to press:

- Any **directional button** (up, down, left, right), OR
- The **Play/Pause** button

The Settings panel will slide in from the bottom of the screen.

### Navigating Settings

Once in Settings:

- Use **up/down** to scroll through options
- Use **left/right** or **select** to toggle switches
- Select options by clicking on them
- Click **Done** button to return to the clock display

### Closing Settings

To exit Settings and return to the clock:

- Click the **Done** button at the bottom of Settings
- Press the **Menu** button on your remote
- Click outside the Settings panel

## Initial Configuration

### Recommended First-Time Settings

For the best initial experience, we recommend:

1. **Keep "Show Base-10 Time" ON**: This helps you learn to read the matrices
2. **Start with "12-Hour Clock"**: Unless you prefer military time
3. **Use "Random RGB" color scheme**: Most visually dynamic
4. **Set pattern interval to "60s"**: Calm enough to observe patterns

### Customizing Your Experience

#### Toggle Base-10 Display

**Setting**: Show Base-10 Time

- **ON**: Traditional time (e.g., "3:42 PM") displayed at bottom
- **OFF**: Only matrix display shown
- **Recommendation**: Keep ON while learning, turn OFF once comfortable

#### Choose Time Format

**Setting**: 24-Hour Clock

- **ON**: Military time format (0:00 to 23:59)
- **OFF**: Standard 12-hour format with AM/PM
- **Note**: First matrix shows 0-2 in 24-hour mode vs 0-1 in 12-hour mode

#### Select Color Scheme

**Setting**: Color Scheme (three options)

1. **Random RGB (Each Square)**
   - Every lit square gets a random color (red, green, or blue)
   - Most dynamic and colorful
   - Creates a vibrant, chaotic aesthetic

2. **Matrix Colors (Per Matrix)**
   - All squares in each matrix share the same color
   - Each of the four matrices can have different colors
   - Balanced between variety and coherence

3. **Single Color (All Matrices)**
   - All lit squares use the same color across the entire display
   - Clean, minimalist look
   - Color changes when patterns update

#### Set Pattern Interval

**Setting**: Pattern Change Interval (four options)

- **5s**: Very dynamic, changes every 5 seconds
  - Best for: Active viewing, meditation, visual stimulation

- **15s**: Moderate movement
  - Best for: Balance between change and stability

- **30s**: Subtle changes
  - Best for: Background display, occasional glances

- **60s**: Calm, changes once per minute
  - Best for: Screen saver mode, minimal distraction

The pattern interval controls how often the lit squares reorganize their positions within each matrix. The time displayed remains accurate; only the visual arrangement changes.

## Learning to Read the Matrix

### Step-by-Step Learning Process

**Phase 1: Training Wheels (Week 1)**
- Keep "Show Base-10 Time" enabled
- Glance at the matrix, then verify with the traditional display
- Focus on reading one digit at a time
- Start with minutes (easier because they change more frequently)

**Phase 2: Building Confidence (Week 2)**
- Try reading the time from matrices before looking at the traditional display
- Check your accuracy
- Gradually reduce reliance on the base-10 display

**Phase 3: Going Independent (Week 3+)**
- Disable "Show Base-10 Time" for short periods
- Re-enable if you get stuck
- Gradually extend the time without the traditional display

**Phase 4: Matrix Mastery**
- Confidently read time from matrices alone
- Base-10 display disabled
- Reading becomes second nature

### Practice Tips

1. **Count Out Loud**: Verbalize the count of lit squares
2. **Use High Contrast**: Ensure your TV brightness is adequate
3. **Pattern Recognition**: Notice common patterns (9 = all lit, 0 = none lit)
4. **Time Awareness**: Check during predictable times (on the hour, etc.)
5. **Daily Practice**: Regular exposure builds proficiency

### Quick Reference Guide

**Common Patterns to Recognize:**

- **0 squares lit** = Digit is 0
- **All squares lit (9 in a 3×3)** = Digit is 9
- **Top row lit (3 squares)** = Digit is 3 (in one possible pattern)
- **Half lit (4-5 squares)** = Mid-range digit

Remember: The exact positions change, but the count always matches the digit!

## Next Steps

Now that you're set up, explore more:

- **[Features](Features.md)**: Detailed breakdown of all features
- **[User Guide](User-Guide.md)**: Advanced usage tips and techniques
- **[Troubleshooting](Troubleshooting.md)**: Solutions to common issues
- **[Technical Details](Technical-Details.md)**: How it works under the hood

### Using as a Screen Saver

Tally Matrix Clock works perfectly as an always-on display:

1. Launch the app
2. Configure your preferred settings
3. Leave it running
4. Your Apple TV will display the clock indefinitely
5. The display updates every second with smooth animations

### Customization Ideas

Experiment with different combinations:

- **Minimalist**: Single color, 60s interval, no base-10 display
- **Party Mode**: Random RGB, 5s interval, 24-hour format
- **Reading Practice**: Matrix colors, 30s interval, base-10 enabled
- **Screensaver**: Single color, 60s interval, no base-10 display

### Share Your Experience

Love Tally Matrix Clock? Consider:

- Rating on the App Store
- Sharing with friends
- Reporting bugs or requesting features on GitHub
- Contributing to the open-source project

## Support

Need help? Check these resources:

- **[User Guide](User-Guide.md)**: Comprehensive usage documentation
- **[Troubleshooting](Troubleshooting.md)**: Common issues and fixes
- **GitHub Issues**: [Report bugs or request features](https://github.com/fluhartyml/Tally-Matrix-Clock/issues)
- **Email Support**: michael@fluharty.com

## Privacy Note

Tally Matrix Clock collects **zero data**. All your settings are stored locally on your Apple TV and never transmitted anywhere. Your privacy is completely protected.

---

Welcome to a new way of experiencing time!

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
