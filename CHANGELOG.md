# Changelog

## 0.1.1

Cases where 0.1.0 held a reply that should have been delivered, or lost count.

- Nothing is held after a run that failed or whose reply was not delivered.
- A run started by hand is delivered.
- A reply that sends a file is never held.
- Links are compared as written, and numbers after `#` count, so two different pages, pull requests or issues no longer match.
- Bookkeeping for jobs that finish together waits its turn instead of being dropped.
- When a streak change can't be written, the old state is removed instead of kept.
- The default notice says "matching", and no longer mentions holding when `hold_repeats` is off.
- Added Known limits, a security policy and CI.

## 0.1.0

First release.
