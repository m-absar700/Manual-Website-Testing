# Testing Observations and Defect Report

## 1. Project Information

- **Project:** Manual Website Testing
- **Website:** The Internet — Herokuapp
- **Browser:** Google Chrome
- **Testing Type:** Manual Functional Testing
- **Tester:** Muhammad Absar Zahid

## 2. Purpose

This document records observations made during manual testing.

It distinguishes expected website behavior from unexpected behavior that could represent a software defect.

## 3. Observation OBS001 — Checkbox Functionality

- **Feature:** Checkboxes
- **Observation:** Checkbox 1 was initially unchecked and became checked after clicking.
- **Expected Behavior:** Checkbox state should change when selected.
- **Result:** Passed.
- **Classification:** Expected behavior.

## 4. Observation OBS002 — Dropdown Functionality

- **Feature:** Dropdown
- **Observation:** Both Option 1 and Option 2 were selected successfully.
- **Expected Behavior:** The dropdown should allow users to select available options.
- **Result:** Passed.
- **Classification:** Expected behavior.

## 5. Observation OBS003 — Login Validation

- **Feature:** Login
- **Observation:** Invalid login credentials were rejected.
- **Expected Behavior:** Invalid credentials should not allow access.
- **Result:** Passed.
- **Classification:** Expected behavior.

**Additional note:** The empty-form test was recorded as passed, but its specific validation message was not captured.

## 6. Observation OBS004 — Add and Delete Elements

- **Feature:** Add/Remove Elements
- **Observation:** Clicking Add Element displayed a Delete button. Clicking Delete removed it.
- **Expected Behavior:** Elements should be added and removed correctly.
- **Result:** Passed.
- **Classification:** Expected behavior.

## 7. Observation OBS005 — Normal Image Loading

- **Feature:** Image Loading
- **Observation:** All normal images checked loaded successfully.
- **Expected Behavior:** Normal images should display correctly.
- **Result:** Passed.
- **Classification:** Expected behavior.

## 8. Observation OBS006 — Intentionally Broken Images

- **Observation ID:** OBS006
- **Feature:** Broken Images
- **Browser:** Google Chrome
- **Observation:** Two images failed to display.
- **Expected Behavior:** The intentionally broken image examples should be identifiable during testing.
- **Actual Result:** Two broken images were identified.
- **Classification:** Informational observation.
- **Confirmed Defect:** No.

### Steps to Reproduce

1. Open The Internet practice website.
2. Navigate to the Broken Images page.
3. Inspect the displayed images.
4. Identify the images that fail to display.
5. Record the number of broken images.

### Conclusion

Two intentionally broken images were found. This was consistent with the purpose of the practice page, so they were not reported as unexpected software defects.

## 9. Defect Summary

| Category | Count |
|---|---:|
| Confirmed unexpected defects | 0 |
| Informational observations | 6 |
| Intentionally broken images | 2 |

## 10. Final Conclusion

The manual testing exercise helped identify expected website behavior and document observations.

No unexpected software defect was confirmed during the selected test scenarios.

This document records the observations made during the beginner QA practice project.
