# Task 2: Booking Engine Bug Fixes

Tests before: 22 pass, 17 fail. Tests after: 25 pass, 14 fail.

| # | Complaint | What the customer saw | Cause | What I changed |
|---|---|---|---|---|
| 1 | C2 | No 11 pm slot on Saturday | slots.js ignored the late closing time | Used lateClose on Friday and Saturday |
| 2 | C3 | 5 pm had the cheap price | pricing.js used > 17 | Changed it to >= 17 |
| 3 | C5 | +91 number was rejected | phone.js only removed spaces | Also removed hyphens, +91, 91 and 0 |

## Screenshots

See the docs/screenshots folder.