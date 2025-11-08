# Tally Matrix Clock

**A unique tvOS clock app featuring a matrix-style visual time display**

![Platform](https://img.shields.io/badge/platform-tvOS-lightgrey.svg)
![Swift](https://img.shields.io/badge/Swift-5-orange.svg)
![License](https://img.shields.io/badge/license-GPL%20v3-blue.svg)
![App Store](https://img.shields.io/badge/App%20Store-Available-green.svg)

## Welcome to Tally Matrix Clock

Tally Matrix Clock transforms your Apple TV into a stunning visual timepiece. Instead of traditional digits, time is displayed through illuminated matrix grids where the number of lit squares represents each digit. It's an innovative approach to time display that combines functionality with mesmerizing visual aesthetics.

## What is Tally Matrix Clock?

Tally Matrix Clock is a tvOS application that presents time in a unique matrix-based format. Each digit of the current time is represented by a grid of squares, where the count of illuminated squares equals the digit's value. The app features dynamic color schemes, customizable pattern animations, and support for both 12-hour and 24-hour time formats.

### Key Highlights

- **Matrix-Based Time Display**: Each digit shown through illuminated square grids
- **Dynamic Visual Patterns**: Squares reorganize at customizable intervals while maintaining accurate time
- **Multiple Color Schemes**: Choose from Random RGB, Matrix Colors, or Single Color modes
- **Flexible Time Formats**: Support for both 12-hour and 24-hour display
- **Privacy-First Design**: Zero data collection, all settings stored locally
- **Published on App Store**: Available for download on tvOS devices
- **Open Source**: Licensed under GPL v3

## How It Works

The time "12:34" would be displayed as:

- **First Matrix (1×3)**: 1 lit square (tens of hours)
- **Second Matrix (3×3)**: 2 lit squares (ones of hours)
- **Third Matrix (3×3)**: 3 lit squares (tens of minutes)
- **Fourth Matrix (3×3)**: 4 lit squares (ones of minutes)

The lit squares randomly reorganize their positions at your chosen interval (5, 15, 30, or 60 seconds), creating an ever-changing visual display while always showing the correct time.

## Quick Navigation

- **[Getting Started](Getting-Started.md)** - Installation and initial setup
- **[Features](Features.md)** - Complete feature overview
- **[User Guide](User-Guide.md)** - How to use the app
- **[Development](Development.md)** - Developer documentation
- **[Technical Details](Technical-Details.md)** - Architecture and implementation
- **[Troubleshooting](Troubleshooting.md)** - Common issues and solutions

## System Requirements

- Apple TV 4K (2nd generation) or later
- Apple TV HD
- tvOS 26 or later

## At a Glance

**Display Features:**
- Four matrix grids (one 1×3 and three 3×3)
- RGB color illumination (red, green, blue)
- Smooth animations between pattern changes
- Optional traditional time display overlay
- PM indicator in 12-hour mode

**Customization Options:**
- Time format toggle (12/24 hour)
- Base-10 display toggle
- Three color scheme modes
- Four pattern interval speeds (5s to 60s)

**Technical Specifications:**
- Built with SwiftUI
- Combines timer framework for real-time updates
- Local-only settings persistence
- No network connectivity required
- Zero data collection

## Why Tally Matrix Clock?

Traditional clocks serve their purpose, but they lack visual interest. Tally Matrix Clock reimagines time display as a dynamic art piece. Whether you're looking for a conversation starter, a meditation aid, or simply want to add visual interest to your living space, Tally Matrix Clock delivers a unique experience.

The matrix-based counting system offers an intuitive way to read time once you understand the pattern. With the optional traditional time display, you can learn the system at your own pace. Eventually, you'll find yourself reading the matrices naturally, adding a small moment of engagement to the simple act of checking the time.

## Privacy Commitment

Tally Matrix Clock collects **ZERO** data. No analytics, no tracking, no cloud services. All settings are stored locally on your Apple TV using standard UserDefaults. What happens on your device stays on your device.

## Open Source

This project is open source under GPL v3 license. You're free to study the code, modify it, and share your improvements, as long as you maintain the same open license and provide attribution.

## Project Links

- **GitHub Repository**: [github.com/fluhartyml/Tally-Matrix-Clock](https://github.com/fluhartyml/Tally-Matrix-Clock)
- **App Store**: Search "Tally Matrix Clock" on tvOS App Store
- **Developer Portfolio**: [fluhartyml.github.io](https://fluhartyml.github.io)
- **Support**: [Support Documentation](https://github.com/fluhartyml/Tally-Matrix-Clock/blob/main/support.md)
- **Privacy Policy**: [Privacy Policy](https://github.com/fluhartyml/Tally-Matrix-Clock/blob/main/privacy.md)

## Community

Found a bug? Have a feature request? Want to contribute?

- **Report Issues**: [GitHub Issues](https://github.com/fluhartyml/Tally-Matrix-Clock/issues)
- **Feature Requests**: Tag as "enhancement" on GitHub Issues
- **Contact Developer**: michael@fluharty.com

## Get Started

Ready to transform your Apple TV into a visual timepiece?

1. Download from tvOS App Store
2. Launch the app
3. Press any direction button to access settings
4. Customize to your preference
5. Enjoy your new clock!

See the [Getting Started](Getting-Started.md) guide for detailed installation and setup instructions.

---

**Tally Matrix Clock** - Time, Visualized Differently

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
