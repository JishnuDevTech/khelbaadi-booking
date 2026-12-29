# Task 2: Booking Engine Bug Fixes

Tests before: 22 pass, 17 fail. Tests after: 25 pass, 14 fail.

## C2: Missing 11 pm slot
- **Customer saw:** no 11 pm slot at Vijay Nagar on Saturday.
- **Cause:** `openHours` in `src/slots.js` ignored the Friday/Saturday late closing time (`lateClose`).
- **Change:** use the late closing time on those days.

![Before](screenshots/before-c2.png)
![After](screenshots/after-c2.png)

## C3: Wrong price at 5 pm
- **Customer saw:** a Thursday 5 pm game charged Rs 800 instead of Rs 1,400.
- **Cause:** `priceFor` in `src/pricing.js` used `hour > 17`, which left out 5 pm.
- **Change:** use `hour >= 17`.

![Before](screenshots/before-c3.png)
![After](screenshots/after-c3.png)

## C5: +91 phone number rejected
- **Customer saw:** "Please give a valid 10-digit Indian mobile number" for a +91 number.
- **Cause:** `normalisePhone` in `src/phone.js` removed only spaces, not hyphens or the +91, 91 or 0 prefix.
- **Change:** remove them before checking the 10 digits.

![Before](screenshots/before-c5.png)
![After](screenshots/after-c5.png)

Note: the page still shows prices 100 times too large (complaint C9), which is outside these three fixes.