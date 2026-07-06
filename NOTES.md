# NOTES

## Fix explanation: PHP 0 booking bug

Short rentals were coming out as PHP 0.00 because `rental_days()` was doing `(to_date - from_date).days` — so a same-day rental gave 0 days. The business rule says both the start and end day count (inclusive billing), so a same-day rental should be 1 day. I just added `+ 1` to the calculation. The weird part is the frontend already had this right — `dayCount` in the JS adds 1 too — so the UI was showing the correct price but the backend was storing 0.

## Double-booking failure example

Jan 5 - Jan 12 (original code wrongly allowed this against the existing Jan 10-15 booking).

## AI use

I used AI to help scan through the codebase and spot the bugs faster. But I went through each fix myself — read the actual code, traced through the logic, checked edge cases (like what happens when a booking starts before an existing one but overlaps into it). I wouldn't ship something I can't explain.
