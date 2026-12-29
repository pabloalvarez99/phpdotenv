# Fix notes: `isBoolean()` accepted whitespace-only values

Recent example of AI-assisted work on code I did not write (2026-12-29).
This lives on my fork only. It has not been submitted or reviewed upstream.
The file is not meant to be part of an upstream PR.

## Issue
Upstream issue: https://github.com/vlucas/phpdotenv/issues/611

`$dotenv->required('FLAG')->isBoolean()` passed for `FLAG="   "`, although `FLAG=""` fails.

## Root cause
`Validator::isBoolean()` rejected only the exact empty string. Other values went to
`filter_var(..., FILTER_VALIDATE_BOOLEAN, FILTER_NULL_ON_FAILURE)`, which trims its
input and returns `false` (not `null`) for the resulting empty string.

## Fix
One line in `src/Validator.php`: check `trim($value) === ''`. Values with padding
around a real boolean (`" yes "`) are still accepted, as the README documents.

## How AI (Claude) was used
- Reading the unfamiliar code: `Validator`, its tests and fixtures, the README.
- Proposing the hypothesis (the empty-string guard runs before `filter_var` trims) and
  checking it with a small `filter_var` script.
- Writing the regression test cases (committed first, and failing) and the fix.

## Verification
Run by Claude on Pablo's machine. Pablo's own line-by-line review is still pending.

PHP 8.5.13, PHPUnit 10.5.67:
- before the change: 288 tests, all passing
- with the new tests only: 292 tests, 4 failures
- with the fix: 292 tests, all passing

To reproduce: `composer install && vendor/bin/phpunit`
