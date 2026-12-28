# MoveWell: phone-layout and privacy test note

All data is simulated. Tested on 27 December 2026 by Claude (an AI assistant) in an automated headless Chromium browser at 360 x 740 px.
**Not tested on a real phone, in Safari, or by a teammate.** Styles were compiled locally in place of the Tailwind CDN, and web fonts did not load.

| Flow checked | Result / issue found | Fix or status |
| --- | --- | --- |
| Teacher: record action and later check (equal access) | Works. Grade 7 gap showed 19 points instead of 20 | Rounding fixed and retested |
| Student: send a fictional concern | Works. No name or text input on the student screen | Passed |
| Teacher: response and later check (student voice) | Works. Low counts show "fewer than 5" | Passed |
| School Leader: problem, action, later check | Both journeys shown | Passed |
| Sideways scrolling at 360 px | None on the screens checked | Passed |
| Top menu on a phone | Stayed fixed and covered much of the screen | Now scrolls away on narrow screens; retested |
| Tap size | Grade filters and Reset button were 40 px high | Raised to 44 px; retested |
| Privacy | URL unchanged; nothing in browser storage or cookies | Passed |
| Console | One blocked-resource message from the offline test setup | No script errors |
| Sensitive wording (period discomfort) | Hidden for Grades 3-5 | **Open:** staff approval needed |

## Still to do
- Try on a real phone and have a teammate follow the steps.
