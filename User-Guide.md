# User Guide

Comprehensive guide to using Tally Matrix Clock effectively.

## Table of Contents

- [Daily Usage](#daily-usage)
- [Reading the Matrix Clock](#reading-the-matrix-clock)
- [Settings Configuration](#settings-configuration)
- [Use Cases & Scenarios](#use-cases--scenarios)
- [Advanced Tips](#advanced-tips)
- [Frequently Asked Questions](#frequently-asked-questions)

## Daily Usage

### Launching the App

**From Apple TV Home Screen:**
1. Navigate to the Tally Matrix Clock icon
2. Click to launch
3. App opens immediately to clock display
4. No login or setup required

**Auto-Launch (Optional):**
- Use tvOS shortcuts to auto-launch on startup
- Configure via Apple TV Settings > Apps

### Basic Operation

**Normal Viewing:**
- Simply let the clock run
- Time updates automatically every second
- Patterns reorganize at your selected interval
- No interaction needed for timekeeping

**Quick Time Check:**
- Glance at the display
- Count lit squares in each matrix
- Verify with traditional display if enabled
- Return to your activity

**Screen Saver Mode:**
- Launch the app
- Leave it running indefinitely
- Works perfectly as an always-on clock
- No screen burn-in risk (patterns change)

### Accessing Settings

**Opening Settings:**
- Press any direction button (up, down, left, right) on remote
- OR press Play/Pause button
- Settings panel slides up from bottom

**Closing Settings:**
- Click "Done" button
- OR press Menu button on remote
- Returns to clock display immediately

### Adjusting Settings

**While in Settings:**
1. Use direction buttons to navigate
2. Click to select options
3. Toggles switch with a single click
4. Radio buttons show checkmark when selected
5. Changes apply immediately

## Reading the Matrix Clock

### Understanding the Layout

The display consists of four matrices arranged horizontally:

```
[1×3]      [3×3]    :    [3×3]      [3×3]
Hours(10)  Hours(1)  :  Minutes(10) Minutes(1)
```

**Visual Separator:**
- 120-point gap between hours and minutes
- Acts as visual "colon" between hours:minutes

### Counting Lit Squares

**The Core Principle:**
Count the number of illuminated squares in each matrix. That count equals the digit value.

**Step-by-Step Process:**
1. Look at a matrix
2. Count only the lit (colored) squares
3. Ignore unlit (dark) squares
4. The count is the digit

**Example Walkthrough:**

Suppose you see:
- First matrix (1×3): 1 lit square
- Second matrix (3×3): 2 lit squares
- Third matrix (3×3): 4 lit squares
- Fourth matrix (3×3): 7 lit squares

**Reading:** 12:47

### Special Cases

#### Reading Zero

**Indicator:**
- No lit squares in a matrix
- All squares remain dark (unlit state)
- Empty matrix = 0

**Examples:**
- 10:08 would show: [1 lit] [0 lit] : [0 lit] [8 lit]
- 20:00 would show: [2 lit] [0 lit] : [0 lit] [0 lit]

#### Reading Nine

**Indicator:**
- All 9 squares lit in a 3×3 matrix
- Maximum possible illumination
- Full matrix = 9

**Examples:**
- 19:59 would show: [1 lit] [9 lit] : [5 lit] [9 lit]
- 09:09 would show: [0 lit] [9 lit] : [0 lit] [9 lit]

#### The PM Indicator (12-Hour Mode)

**Location:**
- Bottom square of the leftmost (1×3) matrix

**Behavior:**
- **Lit** = PM hours (12:00 PM to 11:59 PM)
- **Dark** = AM hours (12:00 AM to 11:59 AM)
- Does NOT count toward the hours tens digit
- Does NOT participate in pattern randomization
- Always accurate regardless of pattern changes

**Examples:**

**3:30 PM:**
- First matrix: 0 lit squares (for tens) + PM indicator lit
- Second matrix: 3 lit squares
- Third matrix: 3 lit squares
- Fourth matrix: 0 lit squares

**3:30 AM:**
- First matrix: 0 lit squares (for tens) + PM indicator dark
- Second matrix: 3 lit squares
- Third matrix: 3 lit squares
- Fourth matrix: 0 lit squares

**12:00 PM (noon):**
- First matrix: 1 lit square (for tens of 12) + PM indicator lit
- Second matrix: 2 lit squares
- Third matrix: 0 lit squares
- Fourth matrix: 0 lit squares

**12:00 AM (midnight):**
- First matrix: 1 lit square (for tens of 12) + PM indicator dark
- Second matrix: 2 lit squares
- Third matrix: 0 lit squares
- Fourth matrix: 0 lit squares

### Reading Practice Exercises

Test your skills with these examples:

**Exercise 1:**
```
[0 lit] [7 lit] : [1 lit] [5 lit]
```
<details>
<summary>Answer</summary>
7:15 (07:15 in 24-hour)
</details>

**Exercise 2:**
```
[1 lit] [4 lit] : [2 lit] [0 lit]
```
<details>
<summary>Answer</summary>
14:20 (2:20 PM in 12-hour with PM indicator)
</details>

**Exercise 3:**
```
[2 lit] [3 lit] : [5 lit] [9 lit]
```
<details>
<summary>Answer</summary>
23:59 (11:59 PM in 12-hour with PM indicator)
</details>

**Exercise 4:**
```
[0 lit] [0 lit] : [0 lit] [0 lit]
```
<details>
<summary>Answer</summary>
00:00 (12:00 AM in 12-hour, no PM indicator)
</details>

### Tips for Faster Reading

**Pattern Recognition:**
- **Empty = 0**: Instant recognition
- **Full (9 in 3×3) = 9**: Instant recognition
- **One row (3 squares) = 3**: Quick pattern
- **Two rows (6 squares) = 6**: Quick pattern

**Chunking Strategy:**
- Read hours as a pair (tens + ones)
- Read minutes as a pair (tens + ones)
- Combine: "12" and "47" = 12:47

**Peripheral Vision:**
- You don't need to count every square individually
- Learn to recognize patterns at a glance
- Trust your visual estimation for common numbers

**Practice Drill:**
1. Read the time
2. Don't verify immediately
3. Wait 5 seconds
4. Glance at traditional display to check accuracy
5. Repeat until confident

## Settings Configuration

### Show Base-10 Time

**Purpose:** Display traditional time format at the bottom of the screen.

**Options:**
- **ON (Default)**: Traditional time shown
- **OFF**: Matrix display only

**When to Enable:**
- Learning to read matrices
- Quick verification needed
- Accessibility requirements
- Shared viewing (not everyone matrix-literate)

**When to Disable:**
- Confident in matrix reading
- Prefer minimalist aesthetic
- Want immersive experience
- Testing your skills

**Recommendation:** Start with ON, gradually transition to OFF as you build confidence.

### 24-Hour Clock

**Purpose:** Choose between 12-hour and 24-hour time format.

**Options:**
- **ON**: 24-hour format (00:00 to 23:59)
- **OFF (Default)**: 12-hour format (12:00 AM to 11:59 PM)

**12-Hour Mode Characteristics:**
- Hours 1-12
- PM indicator active on first matrix
- Traditional display shows AM/PM
- Familiar to most users

**24-Hour Mode Characteristics:**
- Hours 0-23
- No PM indicator
- First matrix can show 0, 1, or 2 lit squares
- Military/international time format

**Choosing Your Format:**
- **Use 12-hour if:** You prefer standard time, want AM/PM clarity
- **Use 24-hour if:** You prefer military time, no ambiguity needed

**Example Comparison:**

| Time       | 12-Hour Display | 24-Hour Display |
|------------|-----------------|-----------------|
| Morning    | 9:30 AM         | 09:30           |
| Noon       | 12:00 PM        | 12:00           |
| Afternoon  | 3:45 PM         | 15:45           |
| Evening    | 8:20 PM         | 20:20           |
| Midnight   | 12:00 AM        | 00:00           |

### Color Scheme

**Purpose:** Control how matrix squares are colored.

**Three Options:**

#### 1. Random RGB (Each Square)

**Behavior:**
- Every lit square gets a random color
- Colors: Red, Green, or Blue
- Maximum variety and chaos
- Changes with every pattern update

**Visual Effect:**
- Vibrant, energetic
- No two patterns look the same
- Chaotic beauty

**Best For:**
- Maximum visual interest
- Entertainment mode
- Party atmosphere
- Demonstrating the app

**Example:**
```
[R G B]
[B R G]
[G B R]
```
Every square has a different random color.

#### 2. Matrix Colors (Per Matrix)

**Behavior:**
- Each matrix assigned one color
- All squares in that matrix share the color
- Four matrices can have four different colors
- Colors change with pattern updates

**Visual Effect:**
- Organized yet varied
- Easy to distinguish matrices
- Balanced complexity

**Best For:**
- General daily use
- Moderate visual interest
- Distinguishing time segments
- Balanced aesthetic

**Example:**
```
Matrix 1: All Red
Matrix 2: All Green
Matrix 3: All Blue
Matrix 4: All Red
```

#### 3. Single Color (All Matrices)

**Behavior:**
- One color selected for entire display
- All lit squares use the same color
- Color changes with pattern updates
- Monochromatic approach

**Visual Effect:**
- Clean, minimalist
- Elegant simplicity
- Focus on geometry over color

**Best For:**
- Minimalist displays
- Screen saver mode
- Reducing distraction
- Professional environments
- Meditation or focus

**Example:**
```
All matrices: All Blue
(Next update might be All Red)
```

### Pattern Change Interval

**Purpose:** Control how frequently lit squares reorganize positions.

**Four Options:**

#### 5 Seconds

**Characteristics:**
- Extremely dynamic
- 12 changes per minute
- 720 changes per hour
- Constant motion

**Experience:**
- Never boring
- Highly engaging
- Requires attention
- Can be distracting

**Best For:**
- Active viewing sessions
- Demonstrating the app
- Meditation with movement
- Entertainment

**Considerations:**
- Too dynamic for background use
- May be overwhelming for extended viewing

#### 15 Seconds

**Characteristics:**
- Moderately dynamic
- 4 changes per minute
- 240 changes per hour
- Regular movement

**Experience:**
- Noticeable changes
- Maintains interest
- Not overwhelming
- Good balance

**Best For:**
- General daily use
- Most versatile setting
- Active and passive viewing
- Default for many users

**Considerations:**
- Sweet spot for most use cases
- Recommended starting point

#### 30 Seconds

**Characteristics:**
- Subtly dynamic
- 2 changes per minute
- 120 changes per hour
- Gentle movement

**Experience:**
- Background-friendly
- Occasional visual interest
- Easy to ignore
- Calm atmosphere

**Best For:**
- Background display
- Work environments
- Occasional glances
- Reduced distraction

**Considerations:**
- Changes may be missed if not watching
- Good for multi-tasking

#### 60 Seconds (Default)

**Characteristics:**
- Minimally dynamic
- 1 change per minute
- 60 changes per hour
- Very subtle

**Experience:**
- Nearly static
- Changes aligned with minute updates
- Maximum calm
- Minimal distraction

**Best For:**
- Screen saver mode
- Always-on display
- Professional settings
- Meditation/relaxation
- Minimal visual noise

**Considerations:**
- Most subtle option
- Recommended for constant use
- Changes feel natural (aligned with time)

### Recommended Setting Combinations

**Beginner Learning Mode:**
- Show Base-10 Time: ON
- 24-Hour Clock: OFF (unless you prefer military time)
- Color Scheme: Matrix Colors (easier to distinguish digits)
- Pattern Interval: 60s (less distraction while learning)

**Expert Mode:**
- Show Base-10 Time: OFF
- 24-Hour Clock: Your preference
- Color Scheme: Random RGB (maximum complexity)
- Pattern Interval: 15s or 30s (interesting but not overwhelming)

**Screen Saver Mode:**
- Show Base-10 Time: OFF (or ON for accessibility)
- 24-Hour Clock: Your preference
- Color Scheme: Single Color (elegant)
- Pattern Interval: 60s (minimal distraction)

**Party Mode:**
- Show Base-10 Time: OFF
- 24-Hour Clock: Either
- Color Scheme: Random RGB
- Pattern Interval: 5s (maximum dynamism)

**Meditation Mode:**
- Show Base-10 Time: OFF
- 24-Hour Clock: Either
- Color Scheme: Single Color
- Pattern Interval: 60s (calm and subtle)

**Work Background:**
- Show Base-10 Time: ON (quick reference)
- 24-Hour Clock: ON (professional)
- Color Scheme: Single Color or Matrix Colors
- Pattern Interval: 60s (minimal distraction)

## Use Cases & Scenarios

### Living Room Display

**Setup:**
- Launch on Apple TV
- Position TV for viewing from couch
- Configure pattern interval to 60s
- Enable base-10 if guests unfamiliar with matrix reading

**Benefits:**
- Replaces traditional wall clock
- Conversation starter
- Visual interest
- Always-on functionality

**Tips:**
- Use Single Color for elegant look
- Enable base-10 display for guests
- 60s interval prevents distraction during TV viewing

### Bedroom Clock

**Setup:**
- Launch before sleeping
- Set to Single Color (reduce light variety)
- Use 60s interval (minimal motion)
- Consider leaving base-10 enabled for 3 AM time checks

**Benefits:**
- Gentle ambient light
- Easy time checking
- No bright LEDs
- Soothing patterns

**Tips:**
- Adjust TV brightness in tvOS settings
- Single Color mode reduces light intensity variation
- Pattern changes are subtle enough not to disturb sleep

### Office/Work Display

**Setup:**
- 24-hour format (professional)
- Matrix Colors or Single Color
- 60s interval (minimal distraction)
- Base-10 ON for quick reference

**Benefits:**
- Professional appearance
- Easy time reference
- Minimal distraction
- Unique office decor

**Tips:**
- Position at natural glance point
- Use 24-hour format
- Keep pattern interval at 60s to avoid distraction

### Learning Tool

**Setup:**
- Base-10 display ON (for verification)
- Start with 60s interval (easier to track)
- Use Matrix Colors (easier to distinguish digits)
- Practice daily

**Benefits:**
- Improves numerical recognition
- Enhances pattern recognition skills
- Teaches counting
- Cognitive exercise

**Tips:**
- Start with verification enabled
- Gradually increase challenge (faster intervals)
- Turn off base-10 for practice sessions
- Time yourself on reading accuracy

### Meditation Aid

**Setup:**
- Single Color scheme
- 60s or even 5s interval (depending on meditation style)
- Base-10 OFF (reduce text distraction)
- Dim room lighting

**Benefits:**
- Gentle visual focus point
- Represents passage of time
- Subtle motion for active meditation
- Minimal distraction

**Tips:**
- 5s interval for active focus meditation (watching patterns)
- 60s interval for passive meditation (background awareness)
- Single Color reduces visual complexity
- Use as a meditation timer (watch time progress)

### Party/Entertainment

**Setup:**
- Random RGB color scheme
- 5s or 15s interval (maximum dynamism)
- Base-10 OFF (cleaner look)
- Crank TV brightness

**Benefits:**
- Unique visual display
- Conversation piece
- Dynamic background
- Impressive demonstration

**Tips:**
- Explain the concept to guests
- Let them try to read the time
- Use fastest interval for maximum effect
- Great icebreaker

## Advanced Tips

### Optimizing for Your Eyes

**If you have difficulty seeing colors:**
- All three colors (red, green, blue) have equal brightness
- Focus on counting squares rather than color
- The contrast with dark background is high
- Traditional display available as backup

**If you have difficulty counting:**
- Start with base-10 display enabled
- Practice reading minutes first (they change often)
- Learn to recognize patterns (full matrix = 9, empty = 0)
- Use Single Color to reduce visual complexity

### Speed Reading Techniques

**Chunking:**
- Read hours as a pair: "12" not "1" and "2"
- Read minutes as a pair: "47" not "4" and "7"
- Combine: "12:47"

**Pattern Memorization:**
- 0 = empty
- 1 = single lit square (any position)
- 2 = two lit squares
- 3 = one row (if arranged that way, but can vary)
- 5 = just over half
- 9 = full matrix

**Estimation:**
- "About half" = 4 or 5
- "Almost full" = 7 or 8
- "Just a few" = 1, 2, or 3

**Peripheral Reading:**
- Don't focus directly on each matrix
- Let your peripheral vision catch the patterns
- Your brain is good at rough counting
- Verify with focused attention if needed

### Customization Strategies

**Match Your Decor:**
- Single Color mode can complement room colors
- Though color is random (R/G/B), you can refresh patterns until you get your preferred color
- Use as accent lighting

**Match Your Activity:**
- Reading/studying: 60s interval, Single Color
- Watching TV: 60s interval, any color scheme
- Hosting guests: 15s interval, Random RGB
- Sleeping: 60s interval, Single Color
- Working: 60s interval, base-10 ON

**Match Your Mood:**
- Calm: Single Color, 60s interval
- Energetic: Random RGB, 5s interval
- Focused: Matrix Colors, 30s interval
- Playful: Random RGB, 15s interval

### Using as a Timer

While not a dedicated timer, you can use Tally Matrix Clock as a visual countdown:

**Example: 30-minute work session**
1. Note the current time (e.g., 2:15)
2. Calculate end time (2:45)
3. Work while glancing at clock
4. Watch for the target time
5. Visual pattern changes help maintain awareness

**Benefits:**
- No alarms or notifications
- Passive time awareness
- Visual representation of time passage
- Less disruptive than timers

### Integration with Other Apps

**Siri Commands:**
- "What time is it?" - Siri responds with time
- "Wake me at 7 AM" - Use Siri for alarms while viewing clock

**Apple TV Features:**
- Use picture-in-picture for multitasking (if supported)
- Switch apps without closing clock
- Return to clock via app switcher

### Troubleshooting Tips

**If squares seem wrong:**
- Remember: count only lit squares
- PM indicator doesn't count toward tens digit
- Verify with base-10 display
- Check if in 12 vs 24-hour mode

**If time seems wrong:**
- Check Apple TV system time
- Verify timezone in Settings > General > Date and Time
- App uses system time (no drift possible)

**If animations are laggy:**
- Close other apps
- Restart Apple TV
- Check tvOS is up to date

## Frequently Asked Questions

### General Questions

**Q: Does this app cost anything?**
A: The app is available on the tvOS App Store. Check the store for current pricing.

**Q: Why are the squares in different positions each time?**
A: This is intentional! Squares randomly reorganize at your chosen interval to create visual interest while maintaining accuracy.

**Q: Can I use this as a regular clock?**
A: Absolutely! That's the primary purpose. It's fully functional as an always-on clock display.

**Q: Does it drain Apple TV battery?**
A: Apple TV devices are plugged in, so there's no battery concern. The app is efficient and uses minimal resources.

### Reading Questions

**Q: How do I know if it's AM or PM?**
A: In 12-hour mode, the bottom square of the leftmost matrix lights up for PM times. In 24-hour mode, hours go from 0-23 (no AM/PM needed).

**Q: What does it mean when no squares are lit?**
A: That digit is 0. For example, 10:05 would show [1 lit][0 lit]:[0 lit][5 lit].

**Q: What does it mean when all 9 squares are lit?**
A: That digit is 9. That's the maximum possible in a 3×3 matrix.

**Q: Why can't the first matrix show more than 2 lit squares?**
A: The tens place of hours never exceeds 2 (maximum hour is 23). The first matrix only needs 3 positions (showing 0, 1, or 2).

**Q: How do I know which matrix is which?**
A: From left to right: Hours(tens), Hours(ones), Minutes(tens), Minutes(ones). There's a larger gap between hours and minutes as a visual separator.

### Settings Questions

**Q: Which color scheme is best?**
A: It's personal preference! Random RGB is most dynamic, Matrix Colors is balanced, and Single Color is minimalist.

**Q: Which pattern interval should I use?**
A: For always-on display or background use: 60s. For active viewing: 15s. For maximum dynamism: 5s. Start with 60s.

**Q: Can I customize the colors beyond RGB?**
A: Currently, the app uses red, green, and blue. These colors were chosen for vibrancy and TV display compatibility.

**Q: Do my settings sync across devices?**
A: Settings are stored locally on each Apple TV. They don't sync across devices.

### Technical Questions

**Q: Does this app collect my data?**
A: No. Zero data collection. All settings stored locally on your device. See the Privacy Policy for details.

**Q: Does it need internet to work?**
A: No. After installation, no internet connection is required.

**Q: Will it burn in my TV screen?**
A: Extremely unlikely. The patterns change positions regularly, preventing static images.

**Q: How accurate is the time?**
A: Perfectly accurate. It uses your Apple TV's system time, which syncs with network time servers.

**Q: Can I use it on iPhone or iPad?**
A: Currently, the app is tvOS-only (Apple TV). iOS versions may come in the future.

### Troubleshooting Questions

**Q: The app won't open settings when I press buttons.**
A: Make sure you're pressing directional buttons or Play/Pause. Try force quitting and relaunching the app.

**Q: The time is wrong.**
A: Check your Apple TV's system time in Settings > General > Date and Time. Ensure timezone is correct.

**Q: The app crashed.**
A: Force quit (double-press TV button, swipe up on app) and relaunch. If it persists, report on GitHub Issues.

**Q: Colors aren't changing.**
A: Check your Pattern Change Interval setting. If set to 60s, changes happen once per minute. Try 5s to see frequent updates.

### Feature Requests

**Q: Can you add more colors?**
A: RGB was chosen intentionally for vibrancy. Feature requests can be submitted on GitHub Issues.

**Q: Can you add seconds display?**
A: Considered but would require more matrices and screen space. May be explored for future versions.

**Q: Can you add custom intervals?**
A: Currently limited to 5s, 15s, 30s, 60s. Custom intervals could be added in future updates.

**Q: Can you add themes?**
A: The current design is intentionally minimalist. Theme suggestions welcome on GitHub Issues.

## Getting Help

If you need additional assistance:

- **GitHub Issues**: [Report bugs or request features](https://github.com/fluhartyml/Tally-Matrix-Clock/issues)
- **Email**: michael@fluharty.com
- **Documentation**: Check other wiki pages (Technical Details, Troubleshooting)

---

Master the matrix. Own your time.

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
