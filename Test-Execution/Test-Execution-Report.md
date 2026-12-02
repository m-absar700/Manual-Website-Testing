# Test Execution Report — Manual Website Testing

## 1. Project Details

- **Project:** Manual Website Testing
- **Website:** https://the-internet.herokuapp.com/
- **Testing Type:** Manual Functional Testing
- **Browser:** Google Chrome
- **Execution Date:** 2 December 2026
- **Tester:** Muhammad Absar Zahid

## 2. Test Execution Results

| Test ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC001 | Checkbox initially unchecked | Checkbox should be unchecked | Checkbox was unchecked | Pass |
| TC002 | Click Checkbox 1 | Checkbox should become checked | Checkbox became checked | Pass |
| TC003 | Select Option 1 | Option 1 should be selected | Option 1 selected | Pass |
| TC004 | Select Option 2 | Option 2 should be selected | Option 2 selected | Pass |
| TC005 | Submit empty login form | Login should be rejected | Passed; validation message not documented | Pass as recorded |
| TC006 | Submit invalid login details | Login should be rejected | Invalid login was rejected | Pass |
| TC007 | Click Add Element | Delete button should appear | Delete button appeared | Pass |
| TC008 | Click Delete | Delete button should disappear | Delete button disappeared | Pass |
| TC009 | Check image loading | Normal images should load | All normal images loaded | Pass |
| TC010 | Inspect broken images | Broken examples should be identifiable | Two intentionally broken images found | Pass |

## 3. Execution Summary

| Metric | Count |
|---|---:|
| Total Test Cases | 10 |
| Passed | 10 |
| Failed | 0 |
| Not Executed | 0 |

**Recorded Pass Rate: 100%**

## 4. Testing Observations

1. Checkbox functionality worked as expected.
2. Dropdown options were selected successfully.
3. Invalid login credentials were rejected.
4. Add Element successfully displayed a Delete button.
5. Delete successfully removed the added element.
6. All normal images checked loaded successfully.
7. Two intentionally broken images were found on the Broken Images page.

## 5. Defect Summary

No unexpected software defect was confirmed during this testing exercise.

The two broken images were intentional examples on the practice website and were not classified as confirmed defects.

## 6. Limitations

- Testing was performed manually.
- Only selected website features were tested.
- No automated testing tools were used.
- The detailed validation message for TC005 was not recorded.
- The report covers the observed results, not every possible website scenario.

## 7. Conclusion

The recorded execution results show that all 10 selected test cases passed.

This exercise provided practical experience in functional testing, test execution, result recording, and basic QA documentation.

**Final Status:** Testing execution completed; documentation prepared for review.
