# Sample Finding: Bottom Navigation Hidden by an Expanded Map

> **Fictional scenario for training.** Not a claim about a real product and not, by itself, a confirmed WCAG failure.

**Finding classification:** Needs verification  
**Platform:** Android native application (illustrative)  
**Location:** Interactive map screen  
**Test method:** Visual and touch interaction  

## Observation

When the map expands, it covers the application's bottom navigation bar. The primary navigation controls are not visible or reachable by direct touch in this state.

## Steps to reproduce

1. Open the application and navigate to the map screen.
2. Expand the map to fill the available view.
3. Attempt to locate and activate the bottom navigation controls by touch.
4. Check whether an obvious alternative navigation or exit control is available.

## Actual result

The bottom navigation is fully covered while the map is expanded. Its controls cannot be activated by touch in that state.

## Expected result

Users can reach essential destinations or leave the expanded map using a discoverable, operable control or alternative route.

## User impact

Users who depend on visible controls or direct touch interaction may have difficulty navigating away from the map. The impact depends on whether another accessible navigation method is provided.

## Applicable requirements

**Do not assign a WCAG failure until verified.** Investigate whether the expanded map is an intentional modal/full-screen state with an operable close or back mechanism; whether navigation is available through an equivalent route; and whether functionality is missed by relevant input methods. Document native platform conventions separately from a demonstrated accessibility violation.

## Suggested remediation

If essential navigation is unavailable, provide an accessible, discoverable path out of the expanded map or restore access to the hidden navigation. Retest the full route-planning workflow.

## Retest

Not performed. Confirm the agreed behavior, available alternatives, and all input methods within scope before changing issue status.
