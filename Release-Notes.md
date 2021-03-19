# WHAT'S NEW IN EACH VERSION
## Version: 1.1.3
- Support for caputuring Shadow DOM element locators
- Minor bug fixes
## Version: 1.1
- New output template for WebdriverIO projects
- Alpha support for capturing Shadow DOM element locators
## Version: 1.0.124
- More information on popup windows
- Minor bug fixes

## Version: 1.0.104
**Improvements:**
- POM Builder can now generate the frame path for an element located inside an iFrame. This frame path can only be used by [TestArchitect](https://www.testarchitect.com). Frame paths help you quickly switch to the desired element using only one “switch frame” action. This approach is more convenient than using multiple `driver.switchTo().frame()` statements like what we usually have to do in Selenium. As a result, we need fewer script lines that achieve the same outcome.
- Added escape sequences to the output locators if necessary.
- Improved UI/UX for **POM Template Configuration** feature: behaviors of the saving and reset functions were changed.
- Improved UI/UX for **Smart Gen** feature: auto-hide valueless fields.
- Improved XPath and CSS Selector algorithms.
- Fixed some other issues reported by our dear users.

**Known Issues:**
- **Test Locator** does not work properly on auto-redirect websites.
- Locator values are not refreshed if you inspect the element in another frame then switch back to the exact previous element.