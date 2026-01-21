# Accessibility Support in My Vital Rhythms

At **Vital Rhythms**, we believe that health tracking should be inclusive. We have designed the app to be as accessible as possible, leveraging iOS system features and custom tactile feedback to ensure a great experience for all users.

---

## 1. Vision & Screen Readers (VoiceOver)
We have optimized Vital Rhythms for **VoiceOver** to ensure that users with visual impairments can navigate their health data with ease.

*   **Descriptive Labels:** Every metric card and chart includes custom `accessibilityLabel` attributes that describe the current value and unit (e.g., "Glucose current value: 5.4 mmol/L").
*   **Actionable Hints:** Elements provide `accessibilityHint` descriptions to explain what happens when you interact with them (e.g., "Double tap to view history").
*   **Navigation:** We use a logical focus order to ensure that navigating via swiping is intuitive and predictable.

---

## 2. Tactile & Haptic Feedback
For many, the "feel" of an app is just as important as the look. Vital Rhythms features a custom-built **Haptics Engine**:

*   **Mechanical Feel:** Our custom "Horizontal Dial" uses precise haptic ticks to simulate the feel of a high-end mechanical watch crown or a physical medical dial.
*   **Confirmation Feedback:** Success and error states are accompanied by distinct system haptics, providing non-visual confirmation when saving data or encountering a permission issue.
*   **Tactile Cues:** Major ticks on dials provide a stronger "thud" haptic, allowing you to count increments without looking at the screen.

---

## 3. Interaction & Motor Support
We recognize that standard sliders and input fields can sometimes be difficult to manipulate.

*   **Adjustable Dials:** Our custom input dials support **Accessibility Adjustable Actions**. When VoiceOver is active, you can simply swipe up or down to increment or decrement values (like age, weight, or glucose) without needing precise dragging.
*   **Large Interaction Targets:** Buttons and interactive cards are designed with generous hit targets to accommodate users with varying degrees of fine motor control.
*   **Gesture Support:** The app includes simple swipe gestures to move between metrics, reducing the need for precise tapping.

---

## 4. Visual Comfort & Contrast
*   **Dynamic Themes:** With over 20+ light and dark themes (from "Onyx" to "Pure White"), users can choose the contrast level that best suits their needs.
*   **Luminance-Aware Text:** Our theme engine automatically adjusts text colors (Primary, Secondary, and Accent) based on the background color's brightness to ensure maximum readability.
*   **Dynamic Type:** We respect system font size settings. The layout is designed to adapt gracefully when users increase the system text size for better legibility.

---

## 5. Apple Watch & Haptics
Vital Rhythms on Apple Watch takes accessibility a step further by using the **Taptic Engine** to provide feedback directly on your wrist, making it a discreet and highly accessible companion for health monitoring.


---

*Healthy rhythms are for everyone. Thank you for using Vital Rhythms.*