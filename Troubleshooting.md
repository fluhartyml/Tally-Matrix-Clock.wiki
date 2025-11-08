# Troubleshooting

Solutions to common issues and problems with Tally Matrix Clock.

## Table of Contents

- [Installation Issues](#installation-issues)
- [Launch & Performance Issues](#launch--performance-issues)
- [Display Problems](#display-problems)
- [Time Accuracy Issues](#time-accuracy-issues)
- [Settings Issues](#settings-issues)
- [Remote Control Problems](#remote-control-problems)
- [Advanced Troubleshooting](#advanced-troubleshooting)
- [Getting Additional Help](#getting-additional-help)

## Installation Issues

### Cannot Find App in App Store

**Problem:** Tally Matrix Clock doesn't appear in App Store search results.

**Possible Causes:**
- App not available in your region
- tvOS version too old
- Search terms not matching
- App Store cache issue

**Solutions:**

1. **Check tvOS Version**
   - Go to Settings > General > About
   - Check Software Version
   - Must be tvOS 26 or later
   - Update if needed: Settings > System > Software Updates

2. **Verify Search Terms**
   - Try exact name: "Tally Matrix Clock"
   - Try variations: "Tally Clock", "Matrix Clock"
   - Search directly from Apple TV (not Siri)

3. **Clear App Store Cache**
   - Force quit App Store app
   - Double-press TV button on remote
   - Swipe up on App Store to close
   - Relaunch App Store

4. **Restart Apple TV**
   - Settings > System > Restart
   - Or unplug for 10 seconds

5. **Check Region Availability**
   - App may not be available in all countries
   - Check with developer or GitHub repository

### Download Fails or Stalls

**Problem:** App download starts but never completes.

**Possible Causes:**
- Poor internet connection
- Apple TV storage full
- App Store server issues

**Solutions:**

1. **Check Internet Connection**
   - Settings > Network > Test Connection
   - Ensure strong Wi-Fi signal
   - Restart router if needed

2. **Check Available Storage**
   - Settings > General > Manage Storage
   - Ensure adequate free space (at least 100MB recommended)
   - Delete unused apps if needed

3. **Cancel and Retry Download**
   - Long-press on app icon
   - Select Cancel Download
   - Wait 30 seconds
   - Try downloading again

4. **Restart Apple TV**
   - Settings > System > Restart
   - Try download again after restart

5. **Check Apple System Status**
   - Visit apple.com/support/systemstatus
   - Check if App Store services are operational

### Installation Fails with Error

**Problem:** Error message appears during installation.

**Possible Error Messages:**
- "Cannot connect to App Store"
- "This app requires a newer version of tvOS"
- "Your account is not authorized"

**Solutions:**

1. **Update tvOS**
   - Settings > System > Software Updates
   - Install any available updates
   - Requires tvOS 26 or later

2. **Sign Out and Back Into Apple ID**
   - Settings > Users and Accounts > [Your Account]
   - Sign out
   - Restart Apple TV
   - Sign back in
   - Try installation again

3. **Check Apple ID Authorization**
   - Ensure you're signed in with valid Apple ID
   - Verify payment method is current (even for free apps)
   - Settings > Users and Accounts

4. **Reset App Store Cache**
   - Go to Settings > Apps > TV App > Reset Cache
   - Restart Apple TV
   - Try installation again

## Launch & Performance Issues

### App Won't Launch

**Problem:** Tally Matrix Clock icon launches but immediately closes or crashes.

**Possible Causes:**
- Corrupted installation
- Incompatible tvOS version
- Insufficient memory
- Software conflict

**Solutions:**

1. **Force Quit and Relaunch**
   - Double-press TV button on remote
   - Swipe up on Tally Matrix Clock to force quit
   - Wait 5 seconds
   - Launch app again

2. **Restart Apple TV**
   - Settings > System > Restart
   - Or unplug for 10 seconds
   - Try launching app again

3. **Reinstall App**
   - Long-press on app icon
   - Select Delete App
   - Confirm deletion
   - Restart Apple TV
   - Reinstall from App Store

4. **Close Other Apps**
   - Double-press TV button
   - Force quit all other running apps
   - Free up system resources
   - Launch Tally Matrix Clock

5. **Check for Updates**
   - App Store > Purchased
   - Check if app update available
   - Install any updates

6. **Factory Reset (Last Resort)**
   - Settings > System > Reset
   - Choose "Reset and Update"
   - This will erase all content
   - Backup important data first
   - Reinstall apps after reset

### App Runs Slowly or Lags

**Problem:** Animations are choppy, UI is unresponsive, or app feels sluggish.

**Possible Causes:**
- Too many apps running
- Low available memory
- tvOS issue
- Background processes

**Solutions:**

1. **Close Background Apps**
   - Double-press TV button
   - Swipe up on all other apps to close
   - Launch only Tally Matrix Clock

2. **Restart Apple TV**
   - Settings > System > Restart
   - Clears memory and background processes

3. **Check Pattern Interval Setting**
   - Open Settings in app
   - If set to 5s, many rapid changes occur
   - Try 60s interval for smoother experience
   - This is a performance optimization

4. **Reduce Visual Complexity**
   - Open Settings
   - Change to Single Color scheme
   - Reduces color calculations
   - May improve performance on older devices

5. **Update tvOS**
   - Settings > System > Software Updates
   - Install latest version
   - Performance improvements often included

6. **Check Apple TV Model**
   - Older Apple TV models may struggle
   - App optimized for Apple TV 4K (2nd gen or later)
   - Consider hardware upgrade if persistent

### App Crashes Randomly

**Problem:** App closes unexpectedly during use.

**Possible Causes:**
- Memory issue
- Software bug
- Corrupted data
- System instability

**Solutions:**

1. **Update to Latest Version**
   - App Store > Purchased
   - Check for app updates
   - Bugs fixed in newer versions

2. **Reinstall App**
   - Delete and reinstall (see instructions above)
   - Fresh installation may resolve corruption

3. **Report Crash**
   - Note what you were doing when crash occurred
   - Report on GitHub Issues with details
   - Include tvOS version and Apple TV model

4. **Check System Logs (Advanced)**
   - Connect Apple TV to Mac via USB-C
   - Open Console app on Mac
   - Filter for "Tally Matrix Clock"
   - Look for error messages
   - Share logs with developer if reporting bug

## Display Problems

### Matrix Squares Not Displaying Correctly

**Problem:** Squares appear wrong, colors missing, or layout broken.

**Possible Causes:**
- Display settings
- HDMI connection issue
- TV compatibility
- App rendering bug

**Solutions:**

1. **Check TV Connection**
   - Ensure HDMI cable firmly connected
   - Try different HDMI port on TV
   - Try different HDMI cable if available

2. **Check Apple TV Display Settings**
   - Settings > Video and Audio > Resolution
   - Try different resolution (1080p vs 4K)
   - Settings > Video and Audio > Dynamic Range
   - Try SDR instead of HDR if issues persist

3. **Restart Both Devices**
   - Restart Apple TV
   - Power cycle TV (unplug for 10 seconds)
   - Reconnect and test

4. **Test with Different Color Scheme**
   - Open Settings in app
   - Try all three color schemes
   - If only one fails, may be rendering issue
   - Report to developer

### Traditional Time Display Not Showing

**Problem:** Base-10 time at bottom of screen is missing.

**Possible Cause:**
- Setting is disabled

**Solution:**

1. **Enable in Settings**
   - Press any direction button to open Settings
   - Check "Show Base-10 Time" toggle
   - Ensure it's ON (switch to the right)
   - Close Settings

2. **If Toggle is Already ON:**
   - Toggle OFF then back ON
   - Close Settings and check display
   - If still missing, restart app

3. **Check Screen Positioning**
   - Some TVs crop edges (overscan)
   - Adjust TV's aspect ratio settings
   - Look for "Just Scan" or "Screen Fit" option on TV
   - Or adjust via Apple TV Settings > Video and Audio > Adjust Display

### Colors Look Wrong or Washed Out

**Problem:** Colors appear dim, washed out, or incorrect.

**Possible Causes:**
- TV settings
- HDMI settings
- Dynamic range mismatch

**Solutions:**

1. **Check TV Picture Mode**
   - Access TV's picture settings
   - Try "Vivid" or "Dynamic" mode for brighter colors
   - Adjust brightness and contrast
   - Disable any "eco" or "power saving" modes

2. **Check Apple TV Video Settings**
   - Settings > Video and Audio > Match Content
   - Try toggling "Match Dynamic Range" OFF
   - Force SDR mode for consistent colors

3. **Try Different Color Scheme in App**
   - Open Settings
   - Try all three color schemes
   - Some may appear more vibrant on your TV

4. **Calibrate TV Colors**
   - Use TV's color calibration settings
   - Increase saturation slightly
   - RGB values should be at full intensity in app

### Matrix Patterns Don't Change

**Problem:** Lit squares stay in same positions, no pattern animation.

**Possible Causes:**
- Long pattern interval
- App paused or frozen
- Time not changing

**Solutions:**

1. **Check Pattern Interval Setting**
   - Open Settings
   - Check "Pattern Change Interval"
   - If set to 60s, changes occur once per minute
   - Try 5s to see frequent changes
   - Verify changes are actually happening

2. **Verify Time is Updating**
   - Enable "Show Base-10 Time" in Settings
   - Watch traditional time display
   - Confirm it updates every second
   - If frozen, app may be crashed

3. **Force Quit and Relaunch**
   - Double-press TV button
   - Swipe up on app
   - Relaunch

4. **Patterns Also Change on Digit Changes**
   - Even with 60s interval, patterns update when time changes
   - Watch for minute transitions (e.g., 3:42 → 3:43)
   - Squares may reorganize at that moment

## Time Accuracy Issues

### Time is Wrong

**Problem:** Clock displays incorrect time.

**Possible Causes:**
- Apple TV system time incorrect
- Wrong timezone
- DST issue

**Solutions:**

1. **Check Apple TV System Time**
   - Settings > General > Date and Time
   - Verify time shown is correct
   - If wrong, that's the source of issue

2. **Enable Automatic Time**
   - Settings > General > Date and Time
   - Turn ON "Set Automatically"
   - Apple TV will sync with NTP servers
   - May take a minute to sync

3. **Verify Timezone**
   - Settings > General > Date and Time > Time Zone
   - Ensure correct timezone selected
   - Manually set if necessary

4. **Check Daylight Saving Time**
   - Automatic time should handle DST
   - Verify your region observes DST correctly
   - Manually adjust if needed during DST transitions

5. **Restart Apple TV**
   - After changing time settings
   - Settings > System > Restart
   - Relaunch app

### Time Doesn't Update

**Problem:** Clock is frozen on a specific time.

**Possible Cause:**
- App is frozen or crashed

**Solutions:**

1. **Force Quit and Relaunch**
   - Double-press TV button
   - Swipe up on Tally Matrix Clock
   - Relaunch app

2. **Verify Time Updates**
   - Enable "Show Base-10 Time" in Settings
   - Watch for seconds to tick by
   - If traditional time updates but matrices don't, report bug

3. **Restart Apple TV**
   - Settings > System > Restart
   - Relaunch app

### PM Indicator Incorrect

**Problem:** Bottom square of first matrix shows PM when it should be AM or vice versa.

**Possible Causes:**
- Wrong time format mode
- System time incorrect
- App bug

**Solutions:**

1. **Verify 12-Hour Mode**
   - Open Settings
   - Check "24-Hour Clock" toggle
   - PM indicator only works in 12-hour mode (toggle OFF)
   - If using 24-hour format, no PM indicator is used

2. **Check System Time**
   - Settings > General > Date and Time
   - Verify current time is correct
   - If system shows PM and indicator is OFF (or vice versa), that's a bug

3. **Note Special Cases**
   - 12:00 PM (noon) = PM indicator should be ON
   - 12:00 AM (midnight) = PM indicator should be OFF
   - These are correct behaviors

4. **Force Quit and Relaunch App**
   - If indicator is definitely wrong
   - Report bug on GitHub with specific time example

## Settings Issues

### Can't Open Settings

**Problem:** Pressing remote buttons doesn't open Settings panel.

**Possible Causes:**
- Wrong button pressed
- App not in focus
- Remote issue
- App bug

**Solutions:**

1. **Try Different Buttons**
   - Press any direction button (up, down, left, right)
   - OR press Play/Pause button
   - Both should open Settings

2. **Ensure App is Active**
   - Make sure app is in foreground (not in app switcher)
   - Click on app if in background
   - Try opening Settings again

3. **Check Remote Battery**
   - Settings > Remotes and Devices > Remote
   - Check battery level
   - Charge if low

4. **Restart App**
   - Force quit and relaunch
   - Try opening Settings immediately after launch

5. **Test Remote**
   - Try navigating to Home screen
   - If remote works elsewhere, issue is app-specific
   - Report bug on GitHub

### Settings Don't Save

**Problem:** Changes to settings don't persist after closing app.

**Possible Causes:**
- Insufficient storage
- File system issue
- Bug in persistence logic

**Solutions:**

1. **Check Available Storage**
   - Settings > General > Manage Storage
   - Ensure adequate free space
   - Delete unused apps/data if needed

2. **Force Quit After Changing Settings**
   - Open Settings, make changes
   - Close Settings (Done button)
   - Force quit app (don't just switch away)
   - Relaunch
   - Check if settings persisted

3. **Reinstall App**
   - Delete app
   - Restart Apple TV
   - Reinstall from App Store
   - Reconfigure settings
   - Test persistence

4. **Report Bug**
   - If issue persists, likely a bug
   - Report on GitHub with specific settings that don't save

### Settings Panel Won't Close

**Problem:** Can't exit Settings panel.

**Possible Causes:**
- UI navigation issue
- Remote button not working
- App bug

**Solutions:**

1. **Press Menu Button**
   - Should dismiss Settings panel
   - Returns to clock display

2. **Click Done Button**
   - Navigate to Done button at bottom
   - Click to close Settings

3. **Force Quit App**
   - If Settings won't dismiss
   - Double-press TV button
   - Swipe up on app
   - Relaunch

4. **Restart Apple TV**
   - If issue persists
   - Settings > System > Restart

## Remote Control Problems

### Remote Not Responding in App

**Problem:** Apple TV remote doesn't work in Tally Matrix Clock but works elsewhere.

**Possible Causes:**
- App focus issue
- Remote pairing issue
- App bug

**Solutions:**

1. **Ensure App is Active**
   - Click on app icon to bring to foreground
   - Try remote again

2. **Restart App**
   - Force quit and relaunch
   - Test remote immediately

3. **Check Remote Pairing**
   - Settings > Remotes and Devices > Remote
   - Ensure remote is paired
   - Re-pair if necessary

4. **Test Different Buttons**
   - Try all direction buttons
   - Try Play/Pause
   - Try Menu button
   - If some work and others don't, report bug

5. **Use iPhone as Remote**
   - Control Center > Apple TV Remote on iPhone
   - Test if touch controls work
   - Helps diagnose if issue is remote or app

### Specific Buttons Don't Work

**Problem:** Some remote buttons work, others don't.

**Expected Behavior:**
- Direction buttons: Open Settings
- Play/Pause: Open Settings
- Menu (in Settings): Close Settings
- Select (in Settings): Toggle/select options

**Solutions:**

1. **Verify Expected Behavior**
   - Only specific buttons trigger specific actions
   - Select button does nothing on main clock display
   - This is intentional design

2. **If Expected Buttons Don't Work:**
   - Restart app
   - Restart Apple TV
   - Re-pair remote
   - Report bug if issue persists

## Advanced Troubleshooting

### Enabling Debug Mode (If Available)

**Note:** Debug features not currently implemented but may be added in future versions.

**Potential Future Features:**
- Console logging
- Performance overlay
- State inspection

### Checking System Logs

**For Developers or Advanced Users:**

1. **Connect Apple TV to Mac via USB-C**
2. **Open Console App on Mac**
3. **Select Apple TV in Sidebar**
4. **Filter for "Tally Matrix Clock"**
5. **Look for Error Messages or Crashes**
6. **Copy Relevant Logs**
7. **Share with Developer when Reporting Bugs**

### Resetting All Settings

**Problem:** Want to restore default settings.

**Current Limitation:** No "Reset to Default" button in app.

**Workaround:**

1. **Delete and Reinstall App**
   - This clears all settings
   - App will launch with defaults

2. **Manually Reset Each Setting:**
   - Show Base-10 Time: ON
   - 24-Hour Clock: OFF
   - Color Scheme: Random RGB
   - Pattern Interval: 60s

### Force Quitting Apps (Detailed)

**Step-by-Step:**

1. **Double-Press TV Button on Remote**
   - Shows app switcher with running apps

2. **Navigate to Tally Matrix Clock**
   - Swipe left/right to find app

3. **Swipe Up on App Card**
   - Removes app from running apps
   - Forces complete quit

4. **Press Home Button**
   - Returns to Home screen

5. **Relaunch App**
   - Find icon and click to open fresh

### Reinstalling App (Detailed)

**Step-by-Step:**

1. **Navigate to App Icon on Home Screen**
2. **Long-Press on Icon** (press and hold)
3. **Select "Delete" or "Remove App"**
4. **Confirm Deletion** when prompted
5. **Restart Apple TV**
   - Settings > System > Restart
6. **Open App Store**
7. **Search for "Tally Matrix Clock"**
8. **Click Download/Get**
9. **Wait for Installation**
10. **Launch App and Reconfigure Settings**

## Getting Additional Help

### Before Requesting Help

Collect this information:

1. **Apple TV Model**
   - Settings > General > About > Model
   - Example: Apple TV 4K (2nd generation)

2. **tvOS Version**
   - Settings > General > About > Software Version
   - Example: tvOS 26.1

3. **App Version**
   - Long-press app icon > App Info (if available)
   - Or check App Store > Purchased

4. **Problem Description**
   - What were you doing?
   - What did you expect to happen?
   - What actually happened?
   - Can you reproduce it?

5. **Steps to Reproduce**
   - Detailed steps to recreate the issue
   - Include settings you were using

6. **Screenshots (If Possible)**
   - Take screenshot: Hold TV button + Volume Up button
   - Screenshots saved to Photos app
   - Transfer to iPhone/Mac via AirDrop

### Reporting Bugs on GitHub

1. **Visit GitHub Issues**
   - [github.com/fluhartyml/Tally-Matrix-Clock/issues](https://github.com/fluhartyml/Tally-Matrix-Clock/issues)

2. **Search Existing Issues**
   - Check if someone already reported the bug
   - Add comment if exists, don't create duplicate

3. **Create New Issue**
   - Click "New Issue"
   - Choose "Bug Report" template (if available)

4. **Fill Out Template**
   - Clear, descriptive title
   - All information from "Before Requesting Help" section
   - Any additional context

5. **Be Responsive**
   - Developer may ask follow-up questions
   - Provide additional info if requested
   - Test proposed fixes

### Requesting Features

**GitHub Issues** for feature requests:

1. Tag as "enhancement"
2. Describe the feature clearly
3. Explain use case (why is it useful?)
4. Provide examples or mockups if possible
5. Be open to feedback

**Common Feature Requests:**
- Custom colors beyond RGB
- Seconds display
- Custom pattern intervals
- Themes or skins
- Sound effects

### Contacting the Developer

**Email:** michael@fluharty.com

**Include:**
- Subject: "Tally Matrix Clock - [Brief Issue]"
- All info from "Before Requesting Help"
- Attach screenshots if relevant

**Response Time:**
- Usually within 1-2 weeks
- May vary based on complexity
- Be patient!

### Community Support

**GitHub Discussions (If Enabled):**
- Ask questions
- Share tips
- Help other users
- Discuss features

**Social Media:**
- Share your experience
- Tag the developer
- Connect with other users

## Known Issues

### Current Known Issues

Check GitHub Issues page for current known issues:
[github.com/fluhartyml/Tally-Matrix-Clock/issues](https://github.com/fluhartyml/Tally-Matrix-Clock/issues)

**As of documentation writing:**
- No major known issues

**If you discover an issue not listed:**
- Report it on GitHub
- Helps other users and developer

## Frequently Asked Questions (Troubleshooting)

**Q: Why does the app use so much battery?**
A: Apple TV devices are plugged in and don't have batteries. The app uses minimal power.

**Q: Why do the colors keep changing?**
A: This is intentional. Colors regenerate when patterns update (at your chosen interval).

**Q: Why can't I see seconds?**
A: The app doesn't display seconds. Time is accurate to the second, but only hours and minutes are shown.

**Q: Can I make the squares bigger/smaller?**
A: No, square size is fixed at 80×80 points for optimal TV viewing.

**Q: Can I change the background from black?**
A: No, black background provides maximum contrast and best visual effect.

**Q: Why does the PM indicator sometimes seem wrong?**
A: Ensure you're in 12-hour mode and system time is correct. 12:00 PM (noon) = indicator ON, 12:00 AM (midnight) = indicator OFF.

**Q: The app is using too much storage. How can I reduce it?**
A: The app is very small (< 10MB typically). If storage is an issue, it's likely another app.

---

Most issues can be resolved with a simple restart. When in doubt, force quit and relaunch!

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
