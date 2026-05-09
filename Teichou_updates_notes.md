# Teichou Updates Notes

This branch captures the Bazaar work that was tested locally in `bazaar_test` before being uploaded to the fork.

## Functional changes

- Fixed the Bazaar Lua flow so the script can work with `lsqlite3` through MacroQuest package loading from the local test copy.
- Added safer scan pacing so Bazaar searches do not hammer the UI as hard during item checks.
- Added scan progress feedback with cancel support and a visible progress bar.
- Added automatic price updates after scans when enabled.
- Added configurable undercut range support using minimum and maximum percent values.
- Added support for raising prices when current price is far below the calculated target.
- Added support for skipping named sellers through the `Don't undercut` setting.
- Added `Next Lowest Price` and `Next Lowest Trader` columns in the trader items table.
- Changed the `Lowest Trader` display so it can show the true lowest trader, including the current player when they are already lowest.
- Kept pricing logic separate from display logic so target-price calculations still use the correct eligible comparison seller.

## UI and usability updates

- Reworked the trader items scan row so the scanning item name no longer makes the progress area jump around.
- Improved the scan progress bar handling and centered percentage overlay behavior.
- Renamed table columns for clarity:
  - `Trader` -> `Lowest Trader`
  - `Next Lowest` -> `Next Lowest Price`
  - `Next Trader` -> `Next Lowest Trader`
- Added and adjusted pricing controls in the UI for undercut ranges, raise-underpriced behavior, and advanced pricing options.
- Cleaned up noisy trader-window logging so the script does not claim it is reopening the trader window on every search.

## Data and scan behavior fixes

- Fixed stale scan data so lowest-trader fields are cleared and rebuilt per scan instead of carrying bad values forward.
- Fixed table row rendering so each item draws on its own row instead of values drifting across columns.
- Made next-lowest seller selection use the next different seller rather than duplicating the first seller.
- Updated target-price recalculation paths so manual price-set actions stay in sync with competitive pricing data.

## Supporting file updates

- `init.lua` contains the main behavior, UI, scan, pricing, and progress-bar changes.
- `baz_utils.lua` includes the supporting utility adjustment from the local tested copy.
- `bazaar_db.lua` was already aligned with the tested copy, so no extra repo change was needed there for this upload.
