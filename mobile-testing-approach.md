# A Practical Approach to Mobile Accessibility Testing

## 1. Know what you are testing

**Native app:** installed iOS or Android software using platform interfaces and services. **Mobile web:** a website used through a mobile browser. **Hybrid app:** a native experience containing web-based components. The distinction matters because system controls, browser behavior, and app-specific behavior may differ.

## 2. Establish the test context

Record the device model, operating system, app build or website URL, browser (when relevant), screen orientation, text size, zoom/display settings, input method, and accessibility features actually enabled.

## 3. Choose meaningful tasks

Test complete tasks such as searching for a destination, opening a route, selecting a date or time, dismissing a dialog, and returning to the previous screen. Include initial and error states, expanded controls, and changes after scrolling.

## 4. Check visual presentation and touch interaction

Look for text clipping, content covered by navigation or overlays, insufficient contrast, controls that are difficult to activate, reliance on color only, and functionality unavailable when orientation or text settings change. Check whether important content remains reachable when a map or modal takes over the display.

## 5. Exercise alternative interaction methods

Where within the agreed testing scope, evaluate external keyboard operation, assistive technology navigation (VoiceOver on iOS or TalkBack on Android), switch or voice input, and related behaviors. Separate results by method; touch-only testing cannot establish how a screen reader announces or operates a control.

## 6. Evaluate against the right requirement

Start with the barrier and its observed impact, then consult the exact applicable WCAG success criterion and project requirements. Familiar criteria for investigation might include 1.4.3 Contrast (Minimum), 1.4.4 Resize Text, 1.4.10 Reflow, 1.4.11 Non-text Contrast, 2.1.1 Keyboard, 2.5.1 Pointer Gestures, 2.5.8 Target Size (Minimum), and 3.3.2 Labels or Instructions. Applicability and exceptions must be assessed case by case; do not assign these automatically.

## 7. Classify the evaluation outcome

- **Confirmed failure:** evidence demonstrates the relevant requirement is not met.
- **Needs verification:** further testing or scope information is necessary.
- **Usability observation:** user experience could be improved, but a WCAG failure has not been demonstrated.

## 8. Document and retest

Write repeatable steps, actual and expected results, affected tasks and users, relevant WCAG mapping, evidence, and an outcome-oriented remediation. After a fix, repeat the steps and examine surrounding interactions for regressions.
