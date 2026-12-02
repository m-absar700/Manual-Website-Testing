# Test Cases — Manual Website Testing

## Project Information

- **Project:** Manual Website Testing
- **Website:** https://the-internet.herokuapp.com/
- **Testing Type:** Functional Testing
- **Browser:** Google Chrome

## Test Case 1 — Checkbox Initially Unchecked

- **Test ID:** TC001
- **Feature:** Checkboxes
- **Objective:** Verify the initial state of Checkbox 1.
- **Steps:**
  1. Open the website.
  2. Navigate to Checkboxes.
  3. Observe Checkbox 1.
- **Expected Result:** Checkbox 1 should initially be unchecked.
- **Actual Result:** Checkbox 1 was initially unchecked.
- **Status:** Pass

## Test Case 2 — Click Checkbox 1

- **Test ID:** TC002
- **Feature:** Checkboxes
- **Objective:** Verify checkbox selection.
- **Steps:**
  1. Open the Checkboxes page.
  2. Click Checkbox 1.
- **Expected Result:** Checkbox 1 should become checked.
- **Actual Result:** Checkbox 1 became checked.
- **Status:** Pass

## Test Case 3 — Select Option 1

- **Test ID:** TC003
- **Feature:** Dropdown
- **Objective:** Verify Option 1 selection.
- **Steps:**
  1. Open the Dropdown page.
  2. Open the dropdown list.
  3. Select Option 1.
- **Expected Result:** Option 1 should be selected.
- **Actual Result:** Option 1 was selected successfully.
- **Status:** Pass

## Test Case 4 — Select Option 2

- **Test ID:** TC004
- **Feature:** Dropdown
- **Objective:** Verify Option 2 selection.
- **Steps:**
  1. Open the Dropdown page.
  2. Open the dropdown list.
  3. Select Option 2.
- **Expected Result:** Option 2 should be selected.
- **Actual Result:** Option 2 was selected successfully.
- **Status:** Pass

## Test Case 5 — Submit Empty Login Form

- **Test ID:** TC005
- **Feature:** Login
- **Objective:** Verify empty form submission.
- **Steps:**
  1. Open the Login page.
  2. Leave the username and password fields empty.
  3. Click Login.
- **Expected Result:** Login should be rejected.
- **Actual Result:** Recorded as passed; specific validation message was not documented.
- **Status:** Pass (as recorded)

## Test Case 6 — Submit Invalid Login Details

- **Test ID:** TC006
- **Feature:** Login
- **Objective:** Verify rejection of invalid credentials.
- **Steps:**
  1. Open the Login page.
  2. Enter invalid login details.
  3. Click Login.
- **Expected Result:** Login should be rejected and an error message should appear.
- **Actual Result:** Invalid login was rejected.
- **Status:** Pass

## Test Case 7 — Add Element

- **Test ID:** TC007
- **Feature:** Add Element
- **Objective:** Verify that an element can be added.
- **Steps:**
  1. Open the Add/Remove Elements page.
  2. Click Add Element.
- **Expected Result:** A Delete button should appear.
- **Actual Result:** Delete button appeared.
- **Status:** Pass

## Test Case 8 — Delete Element

- **Test ID:** TC008
- **Feature:** Delete Element
- **Objective:** Verify that an added element can be removed.
- **Steps:**
  1. Open the Add/Remove Elements page.
  2. Add an element.
  3. Click Delete.
- **Expected Result:** The corresponding Delete button should disappear.
- **Actual Result:** Delete button disappeared.
- **Status:** Pass

## Test Case 9 — Check Image Loading

- **Test ID:** TC009
- **Feature:** Image Loading
- **Objective:** Verify normal image loading.
- **Steps:**
  1. Open the relevant image page.
  2. Inspect the normal images.
- **Expected Result:** Normal images should load successfully.
- **Actual Result:** All normal images checked loaded successfully.
- **Status:** Pass

## Test Case 10 — Inspect Broken Images

- **Test ID:** TC010
- **Feature:** Broken Images
- **Objective:** Identify intentionally broken image examples.
- **Steps:**
  1. Open the Broken Images page.
  2. Inspect the displayed images.
  3. Record the number of images that fail to display.
- **Expected Result:** Broken image examples should be identifiable.
- **Actual Result:** Two intentionally broken images were identified.
- **Status:** Pass

---

## Test Case Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 10 |
| Passed | 10 |
| Failed | 0 |
| Not Executed | 0 |

**Note:** Pass results are based on the recorded practice execution. TC005 should be supplemented with the actual validation message if available.
