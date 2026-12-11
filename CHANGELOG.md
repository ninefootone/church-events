# Changelog

All notable changes to Church Events are documented here.

## 1.7.60

### Fixed
- ChurchSuite import now looks 12 months ahead. Without `date_end` the embed feed only returned ~3–4 months, so later events never appeared. A `date_end` already in the feed URL is left alone.

### Added
- Warning in the sync log and Settings "last sync" message when the feed returns as many events as its `per_page` limit (i.e. it was probably cut off). Trashing of removed events is skipped for that sync so a truncated feed can't delete real events.

## 1.7.59

### Security
- FullCalendar 6.1.11 is now bundled in `assets/vendor/fullcalendar/` instead of loaded from `cdn.jsdelivr.net`, so a compromised CDN can no longer run script on client sites. Same npm file that jsDelivr was serving.

## 1.7.58

### Security
- Fixed a cross-site scripting (XSS) hole in the front-end event views. Event titles and category names were decoded from HTML entities and then inserted into the page as HTML, so an event named e.g. `&lt;img src=x onerror=...&gt;` in ChurchSuite or Google Calendar would run script for every visitor, including logged-in admins. Titles, category names, image URLs, event links and share-button data are now escaped in the cards, list, modal and calendar views (including the FullCalendar event content).
- Category colours are only used in inline styles when they are plain hex colours.
- Feed fetches (ChurchSuite and Google) now use `wp_safe_remote_get()`, which refuses private/local addresses and unsafe redirects. Previously the "public address" check only ran when the setting was saved.
- "Clear Event Cache" now checks the user can manage options, as well as the nonce.

## 1.7.57

### Added
- `[church_events_calendar]` now accepts `controls="off"` (also `false`, `no`, `0`) to hide the toolbar, matching `[church_events_list]`. Previously the attribute was silently ignored on the calendar shortcode and the toolbar still rendered. With controls off, only the default view (or the `layout=` view) is shown, since the view toggle is part of the toolbar.
- `controls="off"` is now documented for both shortcodes on the Shortcodes reference page and in the README.

### Fixed
- The site filter dropdown called `count()` on the `get_terms()` result before checking `is_wp_error()`. If the `event-site` lookup ever returned a `WP_Error`, PHP 8 would throw a fatal `TypeError` and break the page. The error check now runs first, so the dropdown is simply skipped.
- README example used `layout="grid"`, which isn't a valid value (it silently fell back to cards); now `layout="cards"`.

## 1.7.56

### Added
- Optional `NFO_GITHUB_TOKEN` constant in wp-config.php. When set, update checks to GitHub are authenticated, which raises GitHub's limit from 60 checks an hour per server IP to 5,000 an hour for the token. Without it, updates work exactly as before. Use a classic token with no scopes and no expiry; never commit it to this repo.

## 1.7.55

### Added
- `hide_repeats` attribute on `[church_events_list]`. `hide_repeats="yes"` shows one card/row per repeating ChurchSuite series (its next date, with the "Repeats • next …" label and the modal's Other dates list) — e.g. for a featured-events strip where a weekly event would otherwise fill every slot. `hide_repeats="no"` forces every date; leaving it out follows the site-wide **Repeating Events** setting, so existing shortcodes are unaffected.

## 1.7.54

### Added
- Repeating-event details on single event pages. Two new Elementor dynamic tags under **Church Events**: **Event Repeats (next date)** outputs "Repeats • next 8 Nov" (empty for one-offs, so it works with hide-when-empty), and **Event Other Dates (list)** outputs the next dates in the series with per-date sign-up links (controls: show heading, number of dates). Matching shortcodes `[ce_event_repeats]` and `[ce_other_dates post_id="" limit="5" title="no"]`, documented on the Shortcodes tab.
- These work on every site regardless of the Repeating Events setting, and use the same markup and styling as the modal list.
- `ce_enqueue_core_style()` loads the plugin stylesheet (colour variables + custom CSS) on single event pages, which previously had none.

### Changed
- More space above the "Other dates" heading in the modal.

## 1.7.53

### Added
- When **Repeating Events** is on, a collapsed series is labelled **"Repeats • next 8 Nov"** (the following date) on cards and list (agenda) rows, so visitors can see an event recurs.
- The detail modal shows an **Other dates** list of the next five dates in the series, each with its own sign-up link (ChurchSuite sign-up is per occurrence, so the card's button only books the next date). "More dates to follow" appears when the series continues beyond those five.
- New `event_sequence` REST field (`next`, `dates`, `more`) built by `ce_get_later_occurrences()`. It is only computed on requests carrying `cal_next_only`, so the calendar view does no extra lookups. Null for one-offs, Google events and the last date in a series.
- New translatable strings: `Repeats • next %s`, `Other dates`, `More dates to follow`.

## 1.7.52

### Added
- Optional **Repeating Events** setting (Display tab, default off): show only the next date of a repeating ChurchSuite event in the Cards and List views. A weekly service appears once instead of filling the list; the Calendar view still shows every date.
- The ChurchSuite importer now stores each event's `sequence` ID as `event_sequence_id` meta (empty for one-offs). Existing events pick it up on the next sync.
- New `cal_next_only` REST parameter. The collapse happens in SQL (`ce_filter_next_occurrence_only()`, a `posts_where` filter), keeping the earliest occurrence on or after `cal_after` by date, time then ID — so pagination, `X-WP-Total` and per-block limits count one card per series. Events without a sequence ID (one-offs, Google imports) are never hidden.

## 1.7.51

### Added
- Per-site category exclusion for ChurchSuite imports. A new **Exclude Categories** checkbox list on Settings → Import lets a site skip chosen ChurchSuite categories. Excluded events are not imported, and events already imported from an excluded category are trashed on the next sync. Un-excluding re-imports them on the following sync. Exclusions are stored as ChurchSuite category IDs (new `cs_excluded_categories` setting), so renaming a category in ChurchSuite does not undo them.
- `ce_assign_category()` now stores the ChurchSuite category ID on each `event-category` term (`ce_cs_category_id` term meta). Categories become selectable in the exclusion list once a sync has run on this version.

## 1.7.50

### Changed
- View pills now lead with the default view. The pill for the configured default view (Calendar/Cards/List) is rendered first in the toolbar, instead of always following the fixed calendar → cards → list order. The remaining pills keep their relative order, and the change is display-only — `enabled_views` and the active-view logic are unaffected.

## 1.7.49

### Fixed
- The sync cron event now self-heals. Previously the event was only (re)scheduled on plugin activation and on settings-save, so if `ce_churchsuite_sync` / `ce_google_sync` ever fell out of WordPress's schedule it stayed gone (a plugin update does not fire the activation hook). A new `init` check reschedules the active source's event whenever it is missing, without resetting an existing timer. This ensures the event *exists*; a site whose WP-Cron is not firing (low traffic or a broken loopback) still needs a real server cron hitting `wp-cron.php`.

## 1.7.48

### Added
- Feed fetches now retry on transient failure. `ce_fetch_churchsuite_feed()` and `ce_fetch_google_events()` route through a new `ce_remote_get_retry()` (`includes/http.php`) that re-attempts a `wp_remote_get()` up to twice more (three tries total) with a 2-second backoff whenever it hits a `WP_Error` or a non-200. Most overnight "sync problem" emails were a single slow request while the server was under load from auto-updates or backups; a retry clears those within the same run, so they never become a recorded failure. Retry count (`ce_http_retries`) and backoff (`ce_http_retry_backoff`) are both filterable.
- Sync-failure emails are sent only after failures persist. A consecutive-failure counter (`ce_sync_fail_streak`, maintained by the importers) gates the `error` email behind `ce_sync_fail_threshold()` (default 3, filterable). With the hourly sync that is roughly three hours of sustained failure before an alert, so a single self-healing blip stays silent. The `stale` alert is unchanged and still fires immediately, since it already represents 3+ intervals without a refresh (e.g. cron has stopped).
- Alert emails now include the consecutive-failure count and the last successful sync time (with "X ago"), so a real alert is diagnostic rather than a bare "sync problem".

### Fixed
- The time of the last successful sync is now recorded separately (`ce_last_success_time`, written only on a successful import). Previously a failed run overwrote `ce_last_sync_status['time']` with the failure time, losing the record of when good data last landed; the alert email can now report it truthfully.

## 1.7.47

### Fixed
- `limit_mobile` on `[church_events_list]` was ignored whenever it exceeded `limit_tablet` (e.g. `limit_tablet="2" limit_mobile="3"` showed only 2 cards on mobile, not 3). The tablet cap was emitted at `max-width:1024px`, which also matches mobile widths, and its `display:none !important` was never lifted at the mobile breakpoint — so a wider mobile limit could never re-reveal a card the tablet rule had already hidden. The tablet rule is now bounded to `769px–1024px` so it no longer leaks into mobile. The documented `limit_mobile=""` "inherit tablet" behaviour is preserved by making that fallback explicit in PHP rather than relying on the leak.

## 1.7.46

### Added
- Optional **Show pending events** setting (Display tab, default off). When enabled, ChurchSuite events with a *Pending* status are imported and clearly marked with a configurable "Provisional" badge on cards, list rows and the detail modal (label, colour and position all adjustable, mirroring the featured badge). The month-grid chips are left unmarked. The badge can't be disabled independently — showing pending events without the marker is deliberately not possible.

### Changed
- The 1.7.44 behaviour of always skipping pending events is now the *default-off* state of the new setting. With the setting off, nothing changes; with it on, pending events are imported. Cancelled events remain excluded either way, and the booking button is suppressed on pending events (ChurchSuite doesn't accept sign-ups while pending). Switching the setting takes effect on the next sync.

## 1.7.45

### Changed
- Shortcodes settings tab now documents the `limit`, `limit_tablet`, `limit_mobile` and `featured` attributes on `[church_events_list]`, so the responsive card limits and featured-only filter are discoverable without checking the changelog.

## 1.7.44

### Fixed
- ChurchSuite `pending` (and any other non-confirmed) events were being imported and shown publicly. The importer now only creates/updates events with status `confirmed`; any non-confirmed event already in the system is trashed on the next sync. A missing status is treated as confirmed so a feed change can't stop all imports.

## 1.7.43

### Added
- New **Import → Keep Past Events** setting (1 / 3 / 6 months, default 1) controlling how far back finished events are retained on the calendar. Applies going forward; it does not restore events already trashed. The Google Calendar importer previously kept no past events at all — it now honours the same retention window as ChurchSuite.

## 1.7.42

### Added
- `[church_events_list]` now takes `limit_tablet` and `limit_mobile` to show fewer cards on smaller screens, e.g. `columns="3" limit="3" limit_tablet="2"` for 3-up on desktop and 2-up on tablet/mobile. Applies per instance; the desktop `limit` still drives the fetch.
- New **Interactions → Elementor Mobile Fix** setting (default on): ships the mobile overlap fix in the plugin, so nested Elementor flex containers no longer collapse the stacked cards on small screens. Removes the need for per-site CSS.

## 1.7.41

### Fixed
- Card images could collapse to zero height on mobile inside Elementor flex/grid containers, shrinking the cards so the section below overlapped them. The images used a percentage `padding-top` aspect box, which iOS Safari can resolve against an unresolved/zero containing-block width during nested flex layout. Card image boxes now use the CSS `aspect-ratio` property (via a new `--ce-image-aspect` variable), which resolves against the element's own width and holds its height reliably — matching the approach already used for agenda thumbnails.

## 1.7.40

### Added
- New `featured` attribute on `[church_events_list]`: `[church_events_list featured="true" layout="cards" controls="off"]` shows only featured events. Filtered server-side on the `event-featured` taxonomy, upcoming-only and date-sorted like the standard cards view, and cards open the detail modal on click. Intended as a shortcode replacement for the Elementor `featured_events` Loop Grid where modal-on-click is wanted.

## 1.7.39

### Fixed
- Card view images were cropped from the top instead of the centre on Elementor themes. Elementor's `frontend.min.css` sets `.elementor img { height: auto }`, which has the same specificity as the plugin's `.ce-card-image img { height: 100% }` but loads later, so it overrode the height; `object-fit: cover` then had no fixed height to crop against and the image top-aligned. Card image `height` and `object-fit` are now `!important`, so the cover crop stays centred regardless of theme.

## 1.7.38

### Fixed
- The featured badge and category pill now appear in the calendar hover preview. The hover popover was on its own badge code path that the 1.7.37 category pill never reached; it now uses the same combined title-badge row as the card, list and modal views, honouring the position setting.

## 1.7.37

### Added
- New **Display → Category Pill** setting: show the category pill over the image (default, unchanged) or above/below the title, on the same row as the featured badge and sized to match. Applies to cards, list rows and the detail modal; over-image pills are suppressed when a title position is chosen.

## 1.7.36

### Fixed
- Featured badge in the "below title" position sat too low in card view — the top margin stacked with the card body's own spacing. Card view now uses `margin-bottom` only; agenda/list and modal keep the full spacing above and below.

## 1.7.35

### Added
- Featured events now show a configurable badge, baked into the plugin across card, list, detail-modal and calendar-hover views, instead of relying on a per-site CSS `::before`. New **Display → Featured Badge** settings: show/hide (on by default), editable label text, position above or below the title, and background/text colour pickers. Colours are emitted as `--ce-featured-bg` / `--ce-featured-fg`.

## 1.7.34

### Fixed
- Event modal close button was rendered behind the featured image (neither had a `z-index`, so the later image painted over it), making it invisible on events with an image. Added `z-index` so the button sits above the image. Restyled it as a black circle in the top-right corner overlapping the image, with a subtle shadow for legibility on any background.

## 1.7.33

### Added
- Elementor Loop Grid support for site events. Set a Loop Grid's Query ID to `site_events` and choose the site under Query → Include → Terms; the grid shows that site's upcoming events ordered by event start date rather than publish date.

## 1.7.32

### Fixed
- Calendar area no longer collapses to zero height while loading, which caused the page footer to jump up and then be pushed back down when the grid appeared. The calendar container now reserves its height and the loading spinner is actually visible during the wait. The 1.7.26 fix hadn't taken effect for the `[church_events_calendar]` shortcode: its default view rendered without `is-active` (so it stayed `display:none`), and the spinner's container was only activated at the end of init — after the category and month filter fetches had completed.

### Changed
- The default view now paints before the filter dropdowns are populated. Previously first paint was gated behind the category and month population requests (one of which paginates); these now run after the calendar renders, since they don't affect it.

## 1.7.31

### Added
- Elementor Loop Grid support for featured events. Set a Loop Grid or Posts widget's Query ID to `featured_events` to show upcoming featured events (today onwards) ordered by event start date rather than publish date.

## 1.7.30

### Fixed
- Cards and list views could show a different, incomplete set of events on each load. The REST ordering lacked a unique tiebreaker, so events sharing the same start date and time were returned in an undefined order, which broke pagination (missing and duplicated events). Added post ID as a final sort key for a stable, deterministic order. The calendar grid was unaffected because it fetches all events in range in a single request.

## 1.7.29

### Added
- `[church_events_list]` now accepts `limit="N"` to cap the number of cards/rows shown. A limit also suppresses the Load More button, giving a fixed block of the next N upcoming events — intended for homepage "what's on" sections.
- `[church_events_list]` now accepts `controls="off"` (also `false`/`no`/`0`) to hide the entire toolbar (search, category/site/month filters, and view toggle). Applies to both the cards/list and calendar layouts of this shortcode.

## 1.7.28

### Added
- Elementor Dynamic Tags fixes.

## 1.7.27

### Added
- Native Elementor Dynamic Tags for all event fields, grouped under "Church Events" in the Elementor dynamic tags panel. Eliminates the implicit ACF dependency for formatted date display in Elementor single event templates. Includes formatted Start Date, End Date, and Date Range tags (respecting WordPress date format setting), plus Start Time, End Time, Location, Address, Map Address, Booking URL, Booking Link Text, Signup Enabled, All Day, ChurchSuite ID, and ChurchSuite Category.

## 1.7.26

### Fixed
- Calendar loading spinner now appears immediately on page load, before FullCalendar initialises, rather than only after the grid has rendered

## 1.7.25

### Added
- Calendar grid view now shows a spinner (top-right) while events are loading

## 1.7.24

### Added
- Category pill also overlaid on modal featured image

## 1.7.23

### Added
- Cards view: first category now renders as a coloured pill overlaid on the featured image (top-left), inheriting category colour and luminance-aware text colour
- Pill also renders over the no-image placeholder when no featured image is set

### Changed
- Categories suppressed from card body to prevent double rendering

## 1.7.22

### Changed
- Location and time meta items on event cards now include an explicit icon span (`ce-meta-icon`) to allow site-level CSS

## 1.7.21

### Added
- Featured events now carry a `ce-featured` CSS class on their card and agenda/list items, allowing custom styling of featured events in those views. Exposed via a new `event_featured` REST field.

## 1.7.20

### Fixed
- Modal share button colour now uses CSS custom properties with dark fallback rather than inheriting theme button colour.

## 1.7.19

### Fixed
- Modal share button no longer inherits theme button background styles.

## 1.7.18

### Changed
- Modal share button: left-aligned, borderless, with inline "Share" label alongside the icon.

## 1.7.17

### Changed
- Share button in event modal replaced with a compact icon button; uses the native Web Share API on supported devices (mobile share sheet), falling back to clipboard copy on desktop.

## 1.7.16

### Added
- Share link in event modal: always-visible URL input with a copy-to-clipboard button, appearing alongside the existing "View Details" button when applicable.

## 1.7.15

### Added
- Sync health monitor. Shows a WP Admin notice when the last event sync failed or has gone stale (no successful run within 3× the sync interval), and emails a configured address on entering a failure state. Email is failures-only and sends once per episode, resetting when the sync recovers.

### Notes
- Set the alert address via the `CE_SYNC_ALERT_EMAIL` constant in `includes/sync-monitor.php` (empty disables email; the admin notice still shows).
- Email delivery depends on the site's mail configuration — SMTP is recommended, as the default PHP mailer is often unreliable.
- Stale alerts depend on a sync running or an admin page loading; detecting a fully stalled cron on an unattended site needs external uptime monitoring, which is outside the plugin.

## 1.7.14

### Added
- Calendar grid view now has a configurable week start day (Monday or Sunday), set under Settings → Display. Defaults to Monday, so existing sites are unaffected.

## 1.7.13

### Fixed
- List, agenda and card views now sort same-day events by start time (ascending) rather than leaving them in an undefined order. Applies to all sources.

## 1.7.12

### Changed
- Google Calendar importer now counts untitled events (no title set in the calendar) as *skipped* rather than logging them as errors on every run. They were never a fault — just a content choice at the calendar end.

### Fixed
- ChurchSuite importer now refuses to start if another ChurchSuite import is already running, matching the guard added to the Google importer. Prevents overlapping cron/manual runs from creating duplicate event posts.

## 1.7.11

### Fixed
- Google Calendar importer now refuses to run if another import is already in progress. Overlapping runs (cron firing during a manual sync, or two cron spawns racing) were each inserting the full feed, creating duplicate event posts. A self-expiring lock prevents this; the lock is always released, even if a run errors or bails early.

## 1.7.10

### Fixed
- Google Calendar importer now refuses to run if another import is already in progress. Overlapping runs (cron firing during a manual sync, or two cron spawns racing) were each inserting the full feed, creating duplicate event posts. A self-expiring lock prevents this; the lock is always released, even if a run errors or bails early.

## 1.7.9

### Added
- Per-category colours for events. Categories are seeded with their colour from the ChurchSuite feed on first import; colours can be overridden manually on the category edit screen (Events → Categories) and manual values are never overwritten by sync. Leave the field empty to use the default style.
- Category colours applied on the front end: calendar grid pills (with automatic light/dark text for readability) and category tags on card and list views.

### Changed
- Calendar month grid now renders timed events as block pills (`eventDisplay: 'block'`) so category colours apply correctly.
- Pill text colour now inherits from the event element rather than being forced white, supporting light category colours.

### Notes
- Coloured pills don't change colour on hover (default-styled pills still do).
- Known limitation: a deliberately cleared colour will be re-seeded from ChurchSuite on next sync.

## 1.7.8

### Changed
- ChurchSuite sync now retains past events for 1 month after their start date instead of trashing them as soon as they drop out of the feed — keeps the calendar month grid populated later in the month. Future events removed from ChurchSuite are still trashed promptly, and events older than 1 month are trashed as before (then purged automatically by WordPress after 30 days).

## 1.7.7

### Added
- ChurchSuite importer now reads the `featured` flag from the feed (`signup_options.public.featured`) and assigns events to a new hidden `event-featured` taxonomy.
- New `event-featured` taxonomy (public, hidden from admin UI and nav menus) — enables filtering featured events in Elementor loop grids and other taxonomy-based queries.

### Notes
- The featured term is added or removed on every sync, so featured status stays in step with ChurchSuite.

## 1.7.6 — 2026-06-12

### Fixed
- Removed focus ring on search and filter inputs

## 1.7.5 — 2026-06-12

### Fixed
- Search icon weight increased for better visibility
- Dropdown chevron replaced with heavier stroked version to match reference design
- Search field focus style moved to wrapper element to prevent double border ring

## 1.7.4 — 2026-06-12

### Added
- Search input now includes an inline search icon, injected via a wrapper div in the toolbar markup

## 1.7.3

### Fixed
- Agenda view event image now aligns to the top of the row instead of centre

## 1.7.2

### Fixed
- Dropdown arrow on category, site, and month filters now uses a custom SVG chevron with `appearance: none`, giving consistent cross-browser positioning and spacing

## 1.7.1

### Fixed
- Google Calendar importer now limits fetched events to a 6-month window (`timeMax`) to prevent PHP timeout on calendars with large numbers of recurring events

## 1.7.0

### Added
- Google Calendar importer (`includes/importer-google.php`) — fetches events server-side via the Google Calendar API, with full pagination support, upsert deduplication on Google event ID, all-day event handling, and automatic trashing of events removed from the calendar

## 1.6.9

### Fixed
- XSS: escaped `location`, `address`, `booking_url`, `booking_text`, and `excerpt` fields in front-end JS before injecting into `innerHTML`
- XSS: replaced regex strip-tags on excerpt with safe `textContent` extraction
- XSS: added `safeUrl()` helper to validate booking URL protocol before use in `href`
- Log file moved to `uploads/church-events/` subdirectory with `.htaccess` protection to prevent direct web access
- SSRF: ChurchSuite feed URL now validated against private/loopback IP ranges on save
- Sync key: added minimum length warning (32 characters) when saving a weak server cron key

## 1.6.8

### Fixed
- Calendar prev/next/today buttons moved to right side of toolbar to restore expected position after view toggle buttons were hidden on mobile

## 1.6.7

### Fixed
- Filter dropdowns stacking correctly on mobile (labels now use `flex: 0 0 100%` at 768px breakpoint)
- Cleaned up duplicate and unscoped `.ce-filter-label` CSS rules introduced in v1.6.5

## 1.6.6

### Fixed
- Filter dropdowns not filling available width after being wrapped in label elements in v1.6.5

## 1.6.5

### Added
- Labels above category, site, and month filter dropdowns in the events toolbar
- CSS styles for filter labels (`.ce-filter-label`, `.ce-filter-label-text`) with uppercase, small, weighted text

### Fixed
- Minor indentation inconsistency in site filter label markup in `shortcodes.php`

## 1.6.4

### Fixed
- View toggle buttons (calendar/cards/list) briefly flashing on mobile before being hidden by JS — toggles are now hidden via CSS at mobile breakpoint, before JS executes

## [1.6.3] - 2026-06-08

### Fixed
- Long email addresses in event descriptions no longer overflow the modal on narrow screens

## [1.6.2] - 2026-06-08

### Fixed
- Fix icon placement on event meta

## [1.6.1] - 2026-06-05

### Fixed
- Removed tracked `.DS_Store` files from repository and added macOS metadata files to `.gitignore`.

## [1.6.0] - 2026-06-05

### Added
- Plugin Update Checker v5.5 (Yahnis Elsts) vendored into `lib/` — sites running the plugin can now receive updates via WP Admin → Updates directly from GitHub Releases, with no WordPress.org dependency.

## [1.5.0] — 2026-05-20
### Added
- **Events URL Slug** setting (Display tab) — allows the CPT rewrite slug to be changed per-site (e.g. `church-events`) to avoid conflicts with existing WordPress pages at `/events/`. Defaults to `events` so all existing installs are unaffected
- Permalink rules flush automatically on save when the slug changes; no manual visit to Settings → Permalinks required

### Fixed
- Child pages under `/events/` (e.g. `/events/church-diary/`) returning 404 or redirecting to a same-named event post, caused by the CPT rewrite rules taking priority over the page hierarchy
- Month and category filter REST calls used a hardcoded `/events/` regex to derive the taxonomy base URL; now strips the last path segment dynamically so filters work regardless of slug

## [1.4.4] — 2026-05-20
### Fixed
- Site filter dropdown now hidden when only one site term exists; previously it appeared on single-site installs because the importer correctly creates a term even when ChurchSuite has only one site, leaving `get_terms()` returning a non-empty result

## [1.4.3] — 2026-05-15
### Changed
- Cards grid now responsive by default: 3 columns on desktop (>1024px), 2 on tablet (769–1024px), 1 on mobile (≤768px)
- Uses `min( 2, var(--ce-columns) )` at tablet so a 2-column desktop setting doesn't widen on tablet

## [1.4.2] — 2026-05-15
### Fixed
- `enabledViews` now derived from DOM containers actually present, not from `cfg.enabledViews` (global setting)
- Fixes blank view on mobile when shortcode restricts to a single non-calendar view and the global mobile setting points to a view that isn't rendered

## [1.4.1] — 2026-05-15
### Fixed
- Mobile responsive logic now uses intersection of `cfg.mobileView` with views actually rendered in the embed, not the global enabled views list
- `layout="list"` shortcode with global mobile view set to cards now correctly shows list on mobile

## [1.4.0] — 2026-05-15
### Added
- `layout` attribute on `[church_events_calendar]` — restricts the embed to a single view (`calendar`, `cards`, or `list`), overriding the global enabled views for that embed only
### Changed
- `[church_events_list]` simplified to a single `layout` attribute (`cards`, `list`, or `calendar`) replacing the confusing `view` + `layout` combination
- Old `view=` attribute still honoured silently for backwards compatibility
- Shortcodes reference tab updated to reflect simplified attribute model

## [1.3.9] — 2026-05-15
### Changed
- `[church_events_list]` now uses a single `layout` attribute (`cards`, `list`, `calendar`) in place of the separate `view` and `layout` attributes
- Legacy `view=` attribute still accepted for backwards compatibility

## [1.3.8] — 2026-05-15
### Added
- **Shortcodes** tab in plugin settings — reference page listing all available shortcodes, attributes, and ACF dynamic field keys; no save button, read-only

## [1.3.7] — 2026-05-15
### Changed
- Importer now saves times as `HH:MM` instead of `HH:MM:SS` — consistent with how end times were already stored and removes seconds from ACF dynamic tag output in Elementor
- All-day detection updated to match `HH:MM` format (`00:00` instead of `00:00:00`)
- Field descriptions and ACF instructions updated throughout

## [1.3.6] — 2026-05-15
### Fixed
- PHP parse error introduced in 1.3.4/1.3.5 — orphaned `*/` comment fragment left by a bad string replacement in `meta.php` caused a fatal error on all page loads

## [1.3.5] — 2026-05-15
### Fixed
- ACF field group hook changed from `acf/init` to `after_setup_theme` for reliable load order when called from a plugin
- Removed invalid `readonly` property from ACF field definitions (not a recognised ACF argument; caused fatal on some ACF versions)

## [1.3.4] — 2026-05-15
### Added
- ACF local field group for the Event CPT, registered via `acf_add_local_field_group()`
- All plugin meta fields now appear in Elementor's ACF Dynamic Tag list under "Event Details"
- `event_all_day` and `event_signup_enabled` registered as `true_false` fields — enables conditional visibility in Elementor
- Block is skipped gracefully if ACF Pro is not active

## [1.3.3] — 2026-05-15
### Changed
- Hover preview now only fires on the calendar grid; removed from Cards and List views
- Hover preview setting description updated to reflect this
### Added
- `[ce_event_time]` shortcode — outputs "All Day" or "HH:MM – HH:MM" for use in Elementor single event templates
- `[ce_event_date]` shortcode — outputs formatted start date or date range; respects WordPress date format

## [1.3.2] — 2026-05-15
### Fixed
- **Settings wipe bug**: saving any tab no longer resets fields from other tabs — absent fields fall back to stored value, not hardcoded defaults
- **Resize restores wrong view**: `handleResponsive` now uses a flag to track whether it made the mobile switch, so manual view changes aren't overridden on resize
- **Hover preview offset on calendar**: switched to `position: fixed` with viewport-relative coordinates; clamps to viewport edge horizontally
### Changed
- Fields tab column heading renamed to "Cards & List View" with a note that the same field set applies to both view types

## [1.3.1] — 2026-05-15
### Added
- **Mobile View** setting — choose whether Cards or List replaces the calendar on screens narrower than 768px
- Setting only appears when Calendar is enabled alongside at least one other view

## [1.3.0] — 2026-05-15
### Added
- Three distinct front-end views: **Calendar** (month grid), **Cards** (grid/stack), **List** (agenda rows)
- **Available Views** backend setting — checkboxes let each church choose which views to expose
- Toggle buttons hidden automatically when only one view is enabled
- **Default View** setting scoped to enabled views; self-corrects on save
- `[church_events_list]` shortcode `view` attribute to force cards or list per page
### Changed
- **List Style** setting retired; Cards and List are now first-class views
- `ceConfig.enabledViews` replaces the implicit `defaultView === 'toggle'` convention
- Migration: existing installs upgrade automatically based on previous `list_style` and `default_view` values

## [1.2.27] — 2026-05-15
### Fixed

- Shortcode site and category locking now correctly filters both calendar and list views on initial load
- CalendarView locked values no longer overwritten by setFilters calls from the main controller
- getListFilters now respects locked site and category values from the shortcode
- Version bump to force browser and WordPress cache to pick up updated JS

## [1.2.26] — 2026-05-13
### Added
- Clear Event Cache button on settings page, clears all cached REST API transients with a success notice

## [1.2.25] — 2026-05-13
### Added
- site and category attributes for both [church_events_calendar] and [church_events_list] shortcodes
- When site is set, events are pre-filtered to that church and the site dropdown is hidden
- When category is set, events are pre-filtered to that category and the category dropdown is hidden
- Both attributes can be combined (e.g. a youth page scoped to a single church)

## [v1.2.24] – 2026-05-13
### Fixed
- Site filter dropdown styled consistently with other filters
- Filter bar layout: search field full width, category/site/month dropdowns at equal thirds
### Added
- Added "Site Filter Label" setting in Display tab — choose between "Site" and "Church" for frontend labels
- Responsive filter layout updated to include site dropdown at all breakpoints

## [v1.2.23] – 2026-05-13
### Fixed
- Site filter now works on calendar view
- REST API updated to support event_site filter parameter

## [1.2.22] — 2026-05-13
### Added
- `event-site` taxonomy for filtering events by church site/campus
- ChurchSuite site data imported from `site_ids` field in JSON feed
- Site filter dropdown in toolbar — only renders if site terms exist (graceful fallback for installs not using ChurchSuite sites)

## [1.2.21] — 2026-05-13
### Fixed
- Further settings sanitization improvements to prevent data loss on plugin update

## [1.2.16–1.2.20]
### Added
- Featured image support in agenda list view
### Fixed
- Settings data loss on plugin file upload (additional fields)

## [1.2.15] — 2026-05-08
### Fixed
- Settings data loss on plugin file upload — ChurchSuite URL, cron key, and fallback image fields now preserved when not present in POST data

## [1.2.11] — 2026-05-06
### Added
- Agenda list view: date-left layout with horizontal rules, selectable globally in Events → Settings → Display

## [1.2.10] — 2026-05-06
### Changed
- Agenda list view prep and continued calendar styling improvements
### Fixed
- Defensive sanitization for colour, Google Calendar, and sync interval settings fields

## [1.2.9] — 2026-05-06
### Added
- Month filter navigation (previous/next month)
- Modal close button
### Changed
- Calendar day cell and event pill styling improvements

## [1.2.8] — 2026-05-06
### Added
- Month picker filter replacing date range inputs
### Fixed
- Filter bar layout fixes

## [1.2.7] — 2026-05-06
### Changed
- Toolbar layout: toggle buttons (Calendar/List) moved above filters
- Filters wrapped in `.ce-filters-bar` div for independent styling

## [1.2.6] — 2026-04-27
### Added
- Filter bar layout and styling
- Button and filter layout controls

## [1.2.5]
### Added
- Trash events removed from ChurchSuite feed on sync

## [1.2.4]
### Fixed
- REST API caching rewritten to use `rest_api_init` hook
### Performance
- Transient caching for event REST responses

## [1.2.3]
### Fixed
- Prevent settings wipe on plugin update

## [1.2.2]
### Fixed
- DB indexes for query performance
- Fallback image setting
- Deduplication improvements

## [1.2.1]
### Fixed
- Deduplicate against legacy ACF `event_id` field from WPAllImport

## [1.2.0]
### Added
- Phase 4: ChurchSuite importer with WP-Cron scheduling, deduplication, image handling, and sync status reporting

## [1.1.0]
### Added
- Phase 3: list view pagination, load more, date range filtering, per-page setting

## [1.0.4]
### Fixed
- Set `rest_base` to `events` on CPT registration

## [1.0.0–1.0.3]
### Added
- Phase 1: plugin scaffold, CPT, meta fields, REST API, settings page
- Phase 2: calendar shortcode (FullCalendar), list/grid shortcode, frontend JS
