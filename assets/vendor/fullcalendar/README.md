# FullCalendar (vendored)

- Version: **6.1.11** (must match `CE_FULLCALENDAR_VERSION` in `includes/shortcodes.php`)
- Source: npm `fullcalendar@6.1.11` (the standard bundle), tarball integrity
  `sha512-OOlx/+yFn9k5LnucRzcDmShONBecOVKNN6HHWe8jl7hGzQBmkxO+iD6eBokO6p24EY1PjATqhZkhJqHiCUgx3A==`
- File copied unmodified: `index.global.min.js` (the npm file jsDelivr serves at `/npm/fullcalendar@6.1.11/index.global.min.js`)
- Licence: MIT, see `LICENSE.md` (Copyright (c) 2021 Adam Shaw). Only the MIT standard bundle is used; no premium plugins.

## SHA-256

```
8b8bc35bd120b5a26679ab830f29ad345da898f6757c22a97f8c35801954d481  index.global.min.js
```

## Upgrading

1. `npm pack fullcalendar@X.Y.Z` and check the tarball against `npm view fullcalendar@X.Y.Z dist.integrity`.
2. Copy `index.global.min.js` and `LICENSE.md` here, update the hash above and `CE_FULLCALENDAR_VERSION`.
3. Check the calendar on a real page: month grid, event colours, clicking an event opens the modal.
