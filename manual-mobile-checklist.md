# Manual Mobile Accessibility Checklist

Use as a testing prompt, not as proof of conformance. For each item, record **Pass / Fail / Needs verification / Not applicable**, the exact environment, and evidence.

## Setup and navigation

- [ ] Device, OS, app/browser version, settings, and test method recorded.
- [ ] Key tasks are completable from start to finish.
- [ ] Navigation, back behavior, and dismissal of overlays are understandable and usable.
- [ ] Opening a dialog, keyboard, calendar, or map does not hide essential actions without a usable way to reach them.

## Visual presentation

- [ ] Text and meaningful controls have sufficient contrast against adjacent colors.
- [ ] Differentiation and status do not rely on color alone.
- [ ] Text scaling does not clip, obscure, or remove essential content.
- [ ] Changing orientation (when supported or required by scope) retains information and functionality.
- [ ] Focused or selected states are discernible where relevant.

## Touch and input

- [ ] Touch targets have an adequate activation area or spacing under the applicable requirements.
- [ ] Tasks do not unnecessarily depend on complex or multipoint gestures.
- [ ] Instructions for non-obvious interactions are available.
- [ ] An external keyboard or alternative input method is tested when in scope.

## Forms, search, and dynamic content

- [ ] Fields have understandable visible labels or instructions.
- [ ] Suggestions, pickers, errors, and confirmations can be perceived and operated.
- [ ] Changes in content do not unexpectedly disrupt a user's task.
- [ ] Users can recover from errors and complete the workflow.

## Assistive technology (specialist or separately scoped test)

- [ ] Interactive elements have meaningful accessible names and roles.
- [ ] Reading/focus order follows a sensible sequence.
- [ ] State changes and dynamic messages are communicated appropriately.
- [ ] VoiceOver/TalkBack operation has been explicitly tested and recorded, if claimed.

## Reporting

- [ ] Observed behavior, user impact, WCAG requirement, and suggested remediation are clearly distinguished.
- [ ] Findings do not imply tests or populations were directly observed when they were not.
- [ ] Retest outcome and date are recorded after a correction.
