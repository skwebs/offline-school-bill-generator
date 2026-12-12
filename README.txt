# Offline School Bill Generator — Installable PWA

## Deployment
Upload **all five files** (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`) into the same directory on your HTTPS website.

Example:
- `public_html/offline-school-bill-generator/index.html`
- `public_html/offline-school-bill-generator/manifest.webmanifest`
- `public_html/offline-school-bill-generator/sw.js`
- `public_html/offline-school-bill-generator/icon-192.png`
- `public_html/offline-school-bill-generator/icon-512.png`

Open the page using its HTTPS URL. The service worker installs on the first visit. Open the page once while online so the app shell is cached. In Chrome on Android, use the browser menu → **Install app** (or **Add to Home screen**, depending on browser version).

## Offline behaviour
- The Offline School Bill Generator app shell and its embedded fonts/logo are cached for offline opening after the first successful visit.
- CSV import works offline.
- The Excel reader (SheetJS from jsDelivr) is precached when service worker v7 installs while online. After the updated app has completed one online reload/update, Excel (.xlsx/.xls), CSV, paste-CSV and manual entry are available offline.
- If the service worker update is installed while offline or the CDN is unreachable, Excel import cannot be precached; reconnect and reload once to complete the update. CSV and manual entry remain available offline.
- Printing / Save PDF uses the browser's print dialog.

## Important
- PWA installation requires HTTPS, except for localhost development.
- Keep these files together in the same directory. If deployed under a subdirectory, use that directory's URL to open the app.
- Browser storage (including saved school settings) remains on that browser/device and is not a cloud backup.
- When updating the app, change `CACHE_NAME` in `sw.js` (for example, `offline-school-bill-generator-v2`) so clients receive a fresh cache.

Deployment path: `/offline-school-bill-generator/` (or any directory you choose).
Upload all package files into the same directory on your HTTPS host.


Version 11 updates:
- Print / Save PDF opens a dedicated document containing only generated bill pages.
- Application controls are excluded from the print document.
- Each generated page uses a fixed A4 wrapper and retains the existing 2×2 bill grid and 289mm page content.
- Print preparation waits for fonts and bill images.

Version 8 updates:
- Import configuration now highlights each worksheet that has no Student Name column mapped and lists all affected worksheet names in the validation message.
- Print output now explicitly excludes the application toolbar and import dialog; only generated bill pages are printed.
- Service worker cache updated to nps-demand-bill-v9.


Version 9 print compatibility update:
- Removed forced page breaks from screen preview pages.
- Uses a single legacy page-break rule for printed bill pages, with no trailing break after the final page.
- Reduced the print page height slightly to avoid Android print-engine rounding overflow that can create blank pages in some browsers.


Version 10 — isolated print pipeline
- Printing now opens a dedicated document containing only generated A4 bill pages.
- Each page uses a fixed A4 wrapper with the existing 2×2 bill grid preserved.
- Fonts and images are awaited before invoking the browser print dialog.
- The original application screen and bill markup remain unchanged.


Version 12 cache refresh:
- Uses a new cache name so browsers cannot reuse the previous v11 app-shell cache.
- On activation, older nps-demand-bill caches are removed automatically.


Version 14 print and bill-filter update:
- Fixes a CSS conflict in the isolated print document. The copied application print stylesheet hid the new .print-page wrapper elements, causing Android Chrome Save as PDF to produce a blank page even though the print window preview showed the bills.
- Explicitly keeps the isolated A4 .print-page wrappers visible in print media.
- Uses a new service-worker cache name: offline-school-bill-generator-v2.


Version 14 bill filtering:
- Adds a default-enabled option to skip students whose calculated bill total is exactly ₹0.
- Adds a default-enabled option to show only fee items with a non-empty amount for that student.
- Zero-bill filtering is based on the calculated total, including common and additional fee items; disabling the option restores zero-total bills.
- Fee-item filtering affects bill display only; it does not change the calculated total.
- Updates the service-worker cache name to offline-school-bill-generator-v2.


## v15 updates
- Both Preview sample bills buttons (Import students and Preview settings) now control the same sample-preview state.
- Preview settings contains independent filters for zero-total bills and zero-value fee rows.
- Zero-value fee-row filtering changes display only; bill totals are calculated from all fee items.
- The default National Public School, Kanhauli logo is stored at `assets/nps-logo.png`, not embedded in the HTML.
- Custom logo upload and Restore default logo remain available.
- The service worker precaches the default logo for offline use.


DEFAULT LOGO (v16)
------------------
The supplied National Public School, Kanhauli logo is bundled at:
  assets/nps-logo.png

The app resolves this asset relative to the page URL. Keep the assets folder
beside index.html when deploying. Upload/extract the complete ZIP contents;
do not upload index.html alone. A broken saved custom logo now falls back to
the bundled default logo. The custom logo upload and Restore default logo
features remain available.


MOBILE NAVIGATION (v17)
-----------------------
The public domain label is removed from the top header. On screens up to
700px wide, a Settings button opens an off-canvas "Settings & controls" drawer.
It links to Bill dates, Import students, Fee configuration, School details,
and Preview settings. Selecting a section opens its disclosure panel where
applicable, scrolls to it, and closes the drawer. Escape, backdrop, and close
button dismiss the drawer.


MOBILE SIDEBAR FIXES (v18)
--------------------------
- Fee configuration, School details, and Preview settings each have their
  own unique section ID. All five sidebar links point to actual sections.
- The backdrop now uses an explicit [hidden] display:none rule. It cannot
  intercept page taps while closed.
- Drawer and backdrop visibility/pointer-events are synchronized on open
  and close.
- Escape, close button, backdrop click, and navigation selection close the
  drawer. Focus returns to the Settings trigger when dismissed.
- Keyboard Tab focus is trapped inside the modal drawer while open.
- Viewport height uses dynamic viewport units where supported, with a
  100vh fallback and safe-area padding.
- Drawer closes if the viewport changes to desktop width.


TRUE RESPONSIVE SETTINGS SIDEBAR (v19)
--------------------------------------
All bill configuration controls now live in one sidebar:
- Bill date, billing month and payment deadline
- Import students and import actions
- Fee configuration and additional fee items
- School details and logo controls
- Preview settings and zero-value filters
- Print / Save PDF action

Desktop/tablet: persistent left settings sidebar beside the bill preview.
Mobile (<=700px): the same sidebar slides in from the right using the Settings
button. The main page contains the bill preview only; settings are not duplicated.
The mobile backdrop, Escape handling, focus management, safe-area padding and
viewport changes are supported.


SIDEBAR VERTICAL SCROLLING (v20)
--------------------------------
The settings sidebar now has a fixed title/header and a dedicated vertical
scroll area containing all settings controls. On desktop and mobile, the
sidebar itself remains within the viewport while its settings content scrolls
vertically. Horizontal overflow is clipped; touch momentum scrolling and
overscroll containment are enabled.


Version 21 updates:
- Excel / CSV file chooser text is forced to white for clear contrast on the blue button.
- Print / Save PDF is styled as a fixed sidebar footer, outside the vertically scrolling settings area, so it remains at the bottom while settings scroll.
- Service worker cache version updated to v21.


Version 22 UI/UX refresh:
- Reworked the application visual hierarchy with clearer typography, spacing, surfaces, form controls, accordion sections and action states.
- Improved the bill preview workspace and responsive tablet/mobile presentation.
- Kept Print / Save PDF as a persistent sidebar footer.
- Improved focus visibility and reduced-motion handling.
- Removed the duplicate Preview sample bills action from the import section; the single action remains in Preview settings.
- Preserved billing, fee calculation, import mapping, sample preview, school settings, logo and print logic.
- Service worker cache version updated to v22.


Version 23 workflow refactor:
- Replaced the persistent settings sidebar/mobile drawer with hash-based Preview, Import, Fees and More navigation.
- Moved Bill date, Billing month and Payment deadline into a global bill setup area that remains available across tabs.
- Kept the Print / Save PDF action in a persistent action bar; it remains disabled when no printable bills exist.
- Preview tab contains the bill preview and output/sample settings.
- Import tab contains the existing Excel/CSV import workflow.
- Fees tab contains existing fee configuration and editable names for all six built-in bill items.
- More tab contains school identity settings.
- Built-in bill item labels are saved locally and do not change the stable CSV/import field keys or imported amounts.
- Service worker cache version updated to v23.


Version 24 navigation and settings refactor:
- Replaced four-tab navigation with Bills, a large circular Print / Save PDF action, and Settings.
- Bills is the common workspace; bill preview is not a separate tab.
- All configuration is grouped under Settings: bill dates, import, fee configuration, output/preview options and school details.
- Added a Quick settings modal on the Bills screen for frequently adjusted bill dates and output options. It edits the canonical Settings controls.
- Removed the Common fee section and removed its value from per-student bill calculations.
- Retained existing six bill items, editable item labels, and additional fee item support.
- Persisted bill dates, fee display modes, output toggles, sample count and additional fee item definitions/amounts in localStorage. Existing school details/logo and fee labels continue to persist locally.
- Service worker cache version updated to v24.


Version 25 startup bug fix:
- Fixed a startup ReferenceError caused by reading savedAppSettings while it was still in its temporal dead zone.
- Moved local settings loading before extra fee items are hydrated from saved settings.
- Bumped the service worker cache to v25 so installed PWAs can retrieve the corrected application files.


Version 26 import workflow improvements:
- Bills > Import students now opens the native file selector immediately; it no longer navigates to Settings.
- After a file is selected, the existing import configuration/review modal opens automatically.
- Replaced the compact worksheet dropdown with a visible worksheet selection panel.
- Each worksheet shows its name, data-row count, mapped-field count and mapping readiness.
- Added Select all and Clear worksheet selection actions.
- Selected worksheets retain their per-sheet header row and field mapping controls.
- CSV remains a single selectable data source and Excel supports selecting one or multiple worksheets.
- Existing review, validation, confirmation and replacement safeguards are retained.
- Service worker cache version updated to v26.


Version 27 worksheet mapping and mobile preview improvements:
- Removed inline per-worksheet mapping controls from the import configuration list.
- Each worksheet card now has a dedicated Map fields action.
- Map fields opens a separate accessible modal with header-row selection, field mapping controls and a sample-data preview.
- Mapping changes are staged per worksheet. Save commits the mapping; Cancel/close discards unsaved edits.
- Mapping status and mapped-field count refresh after saving.
- Worksheet mappings remain independent; changing one worksheet does not modify another worksheet's mapping.
- Added a dedicated horizontal viewport around the A4 bill preview. The fixed-width A4 page remains unchanged while the viewport scrolls from its left edge on mobile.
- Print CSS keeps the preview viewport overflow visible so screen scrolling does not affect print output.
- Service worker cache version updated to v27.


Version 28 remapping and mobile horizontal scrolling fix:
- Worksheet cards now always show a full-width, prominent mapping action.
- Unmapped worksheets show "Map fields"; worksheets with existing column mappings show "Remap fields".
- The mapping action remains available after initial mapping so users can revisit and change the header row or any column mapping.
- Added explicit scrollable bill preview region with touch-action pan-x/pan-y, visible horizontal scrollbar affordance and left-to-right layout.
- A4 preview pages have explicit fixed width inside the scroll region and do not shrink to the mobile viewport.
- Preview scroll position resets to the left edge after each render.
- Added a mobile hint explaining horizontal swipe.
- Print layout keeps the viewport overflow visible and retains A4 dimensions.
- Service worker cache version updated to v28.


Version 29: Remap previously imported file from the Bills screen:
- Added a "Remap imported file" action beside Quick settings on the Bills screen.
- The action is hidden until a successful Excel/CSV import has completed.
- After import, original parsed worksheet rows, selected worksheet state, header-row choices and column mappings are retained in memory.
- Clicking Remap imported file reopens the existing import wizard with the previously imported workbook data; it does not ask the user to select the file again.
- Existing mappings and header row choices are preserved when reopening the wizard.
- Users can remap one or more worksheet columns, review the resulting records and confirm.
- Confirmation rebuilds/replaces the current in-memory student records using the revised mappings.
- Canceling remap leaves the current student records and previously saved mappings unchanged.
- The action is available for the current app session; refreshing/reopening the page clears the in-memory import source, consistent with the app's current in-memory student record lifecycle.
- Service worker cache version updated to v29.


Version 30 startup fix:
- Fixed a startup ReferenceError in updateRemapImportedButton().
- Removed the premature startup invocation that accessed importedSourceSheets before its let declaration.
- The Remap imported file button is already hidden in the initial HTML and is updated after a successful import, when the source worksheet state has been initialized.
- Preserved the Bills-screen remapping workflow and retained worksheet/mapping state behavior.
- Bumped service worker cache to v30.


Version 31 bill-date layout:
- In Settings > Bill setup, the Bill dates heading stays left and Billing month selector is aligned to the right on the same row.
- Bill date and Payment deadline inputs are displayed side by side on the next row.
- Quick settings uses the same layout for consistent date configuration.
- If no saved payment deadline exists, the default is the 7th day of the selected billing month (YYYY-MM-07).
- Existing saved payment deadline values are preserved.
- Service worker cache updated to v31.


Version 32 Bill Month label adjustment:
- Changed the left-side heading from "Bill dates" to "Bill Month".
- Removed the duplicate visible "Billing month" label above the month picker on the right.
- The month picker remains aligned on the right in both Settings > Bill setup and Quick settings.
- The second row remains unchanged: Bill date on the left and Payment deadline on the right.
- Added accessible aria-label="Bill Month" to both month picker inputs.
- Service worker cache updated to v32.


Version 33 Bill Month visual grouping and compact spacing:
- Added a subtle light blue-grey background, border and rounded container behind the Bill Month heading and month selector in both Settings and Quick settings.
- Kept the Bill Month label on the left and the month selector on the right.
- Reduced heading padding/margins and month selector height to 34px.
- Reduced Bill date and Payment deadline control heights to 36px and tightened vertical gaps/label spacing.
- Preserved the second-row arrangement and all date-setting behavior.
- Service worker cache updated to v33.


Version 34 sample preview controls layout:
- Kept the Sample bills to show selector and Preview/Hide sample preview action on one horizontal row.
- Selector expands to available width; action button sizes to its label and aligns to the bottom of the selector.
- Zero-bill and zero-fee toggles remain on separate full-width rows below.
- Added a narrow-screen adjustment to reduce button padding/font size while retaining the single-row layout.
- Service worker cache updated to v34.


Version 35 school logo picker and preview:
- Replaced the raw browser file input presentation with a styled Choose image control while retaining the native accessible file input.
- Added a current logo preview in School details. It displays the selected custom logo, or the default school logo when no custom logo is set.
- Preview caption distinguishes the custom logo from the default logo.
- Preview updates after a successful logo selection, on initial settings hydration and after Restore default logo.
- Kept Restore default logo action and existing bill rendering fallback.
- Resized selected images to a maximum 360px dimension and prefers WebP encoding to reduce localStorage usage; falls back to PNG where WebP encoding is unavailable.
- Added a clear preview fallback to the default logo if a stored image cannot load.
- Service worker cache updated to v35.


Version 36 preview and school-logo fixes:
- Fixed Preview sample bills / Hide sample preview action from Settings: it now switches to the Bills screen after updating preview state, so generated sample bills are visible rather than rendered in a hidden screen.
- The same action toggles back to imported bills when clicked again from Settings.
- Updated school logo persistence to write the complete next school-details object before updating the live state.
- On successful save, the selected logo preview and generated bill preview are both refreshed.
- On storage failure, the previous logo remains active and a specific error is logged and shown.
- Removed duplicate sample-preview button label assignments.
- Service worker cache updated to v36.


Version 37 Bills screen sample-preview action:
- Moved the Preview sample bills / Hide sample preview toggle from Settings > Bill output settings to the Bills screen action area beside Quick settings.
- The button label changes to Hide sample preview while sample data is displayed.
- Clicking the button toggles back to imported student bills; the preview remains on the Bills screen.
- Added a distinct active visual state while sample preview is enabled.
- Kept the sample-count selector and zero-value output options in Settings because they remain configuration controls.
- Kept Remap imported file conditional on an existing imported source file, and Import students available as the primary full-width action.
- Removed stale CSS for the old Settings preview button.
- Service worker cache updated to v37.


Version 38 Bills screen sample-count layout:
- Moved the existing Sample bills count selector from Settings > Bill output settings to the Bills screen action area.
- The selected sample count is still saved with application settings and used by the sample preview renderer.
- Reorganized Bills screen actions into two balanced rows:
  Row 1: Quick settings | Sample bills count selector.
  Row 2: Preview/Hide sample preview | Import students, with Remap imported file stacked beneath Import when an imported source is available.
- Kept sample preview count configuration out of Settings; other bill-output configuration remains there.
- Added narrow-screen spacing adjustments while preserving the two-row structure.
- Service worker cache updated to v38.


Version 39 conditional Bills actions and school-logo row:
- Bills action area remains a balanced 2x2 grid.
- When sample preview is OFF: Quick settings, Preview sample bills, Import students, and Remap imported file (only when a source workbook is available).
- When sample preview is ON: the sample-count selector replaces Preview sample bills; Hide sample preview replaces Remap imported file. Remap is hidden during sample preview.
- The Hide sample preview action returns to imported bills and restores the non-preview action state.
- Kept the school-logo preview on the LEFT and Choose image control on the RIGHT within the same existing logo row/card. Restore default logo remains below the row.
- Existing import, remapping, sample-count persistence and logo storage logic retained.
- Service worker cache updated to v39.


Version 40 fixed Bills action positions:
- Kept the Bills screen action area as a stable 2x2 grid in every state.
- Top-left is always Quick settings.
- Top-right is always the sample-preview action: Preview sample bills when preview is off, Hide sample preview when it is on.
- Bottom-left is always Import students.
- Bottom-right is the contextual slot: Sample bills count selector while sample preview is on; Remap imported file when an imported source exists and sample preview is off; otherwise it remains empty.
- This prevents the Preview/Hide sample action from moving between rows when preview/import states change.
- Service worker cache updated to v40.


Version 41 print button disabled-state contrast:
- Removed opacity reduction from the disabled floating print button.
- Disabled button now uses an opaque slate/grey background (#94a3b8) with a fully opaque white printer icon.
- Enabled state remains green.
- This prevents underlying bill content from showing through the disabled button.
- Service worker cache updated to v41.


Version 42 generic branding and compact Bills toolbar:
- Removed the organization-specific brand header and reduced the Bills screen header to a compact sticky action bar.
- Quick settings, sample preview, import and contextual remap/sample-count controls occupy one fixed four-column row.
- Added meaningful compact icons and short labels to the four action slots.
- Removed the National Public School name, address, email, website and logo as fresh-install defaults.
- Fresh installs use neutral demo details: Demo School, Sample Address, City, school@example.com, www.example.com.
- The default bill has no organization logo until the user chooses one.
- Existing user-entered school details and custom logos continue to load from the existing localStorage key and remain saved locally.
- Updated page title, metadata, PWA manifest and app icons to generic School Demand Bill Generator branding.
- Removed the NPS logo asset and its service-worker precache reference.
- Service worker cache updated to school-demand-bill-v42.


Version 43 Bills toolbar layout correction:
- Rebuilt the Bills screen action area to match the supplied reference: one rounded outer container and four equal-width controls in a single row.
- Quick, Sample, Import and Remap now use inline SVG icons and compact labels.
- The toolbar remains sticky at the top while the Bills page scrolls.
- The Remap position remains visible at all times and is disabled until a previously imported source file is available; it is also disabled while sample preview is active.
- Sample/Hide state swaps within the same fixed slot, so the other controls do not shift.
- The sample-count selector remains available through the existing sample-preview workflow, but is not allowed to occupy or displace the four reference toolbar slots.
- Updated service-worker cache to school-demand-bill-v43.


Version 44 toolbar UX correction:
- Fixed the hidden-attribute CSS specificity bug that caused Sample and Hide controls to render on top of each other.
- Fixed the hidden Remap control rendering when no imported workbook exists.
- Removed the extra sample-count selector from the Remap slot so the four toolbar actions remain four clean, equally sized cards.
- Removed inherited sizing constraints that caused excessive blank space inside the sticky toolbar.
- Normalized button dimensions, icon sizing, wrapping, spacing, and disabled-state contrast.
- The four actions remain in a stable order: Quick, Sample/Hide, Import, Remap.
- Updated service-worker cache to school-demand-bill-v44.


Version 45 toolbar refinement:
- Removed the excessive empty vertical area by making the sticky toolbar and its grid content-sized rather than stretch-sized.
- Fixed each action card to a compact 76px desktop / 70px mobile / 64px narrow-mobile height.
- Reduced labels and spacing to improve readability on small screens.
- Kept concise labels (Quick, Sample/Hide, Import, Remap) with consistent icon dimensions.
- Replaced the remap icon with a clear two-way mapping symbol.
- Kept the four action positions stable and retained conditional Sample/Hide and Remap visibility.
- Bumped service-worker cache to school-demand-bill-v45.


Version 46 toolbar:
- Matches the supplied five-action reference layout: Quick, Sample, Import, Remap, Clear.
- Five equal-width action cards in a single row, with matching icon-over-label arrangement, neutral card backgrounds, blue Import action, and red Clear action.
- Responsive sizing scales card height, icons, labels, padding, and gaps to the available viewport width.
- Removed excess space beneath the toolbar by keeping the header content-sized.
- Clear reuses the existing clear-data logic, asks for confirmation, and preserves school details and settings.
- Clear is disabled when there are no imported student records.
- Remap remains disabled until a previously imported source workbook is available.
- Bumped service-worker cache to school-demand-bill-v46.


Version 47 sample-count toolbar fix:
- Restored the sample bill count selector to the fourth toolbar slot while sample preview is active.
- The fourth slot now conditionally switches: Remap when sample preview is off; Sample bills count selector when sample preview is on.
- Fixed the prior CSS rule that permanently hid the sample-count field even after JavaScript removed its hidden state.
- Styled the selector as a compact card matching the other toolbar actions, with a small label and centered dropdown.
- Preserved the five action positions: Quick, Sample/Hide, Import, Remap/Sample count, Clear.
- Bumped service-worker cache to school-demand-bill-v47.


Version 48 school-name width adjustment:
- School name now occupies the full available width of the school identity column.
- The rendered text is horizontally scaled to fill that width for shorter names and fit within it for longer names.
- The calculation runs after bill rendering and again when web fonts finish loading, so screen preview and print use the same fitted layout.
- School name remains a single line; logo, address, email, and website layout are unchanged.
- Bumped service-worker cache to school-demand-bill-v48.


Version 49 school-name stretch preference:
- Added a checkbox directly below School name in School details settings.
- "Stretch school name to fill available width" is enabled by default to preserve the previous v48 appearance.
- When enabled, the school name is horizontally fitted to the available identity-column width.
- When disabled, the school name keeps its natural text width and remains centered.
- Preference is saved in the existing school-details localStorage record and restored on reload.
- Existing users without this preference default to enabled, preserving their current layout.
- Bumped service-worker cache to school-demand-bill-v49.


Version 50 app icon update:
- Replaced the 192x192 and 512x512 PWA app icons with the supplied School Receipt App Icon artwork.
- The same icon is used for the browser favicon and Apple touch icon.
- Updated the installed-app short name to "School Bills".
- Bumped the service-worker cache to school-demand-bill-v50-app-icon so clients refresh the app shell and icon assets.
- The second supplied icon concept was not used.


Version 51 default school logo and Quick action icon:
- If no custom school logo is uploaded, the app's built-in School Receipt app icon (icon-512.png) is now used as the school logo in every bill preview and print output.
- The School logo settings preview always displays the effective logo: custom uploaded logo or the default app icon.
- Restoring the default logo clears the custom image and automatically returns to the app icon.
- Replaced the Quick settings gear with a sliders/tune icon to better communicate configurable quick controls.
- Bumped the service-worker cache to school-demand-bill-v51-default-school-logo.


Version 52 — Compact billing table and configurable UPI payment QR:
- Added a compact billing table option. When enabled, the unused area below fee rows is reduced to a configurable minimum blank area (8, 12, 18, or 24 mm). Disabling compact mode retains the previous flexible table-height behavior.
- Added UPI settings under Bill output settings: enable/disable QR, UPI ID (VPA), payee name, QR size, and payment-note fields (student name, roll number, billing month).
- Each bill receives its own UPI payment URI and QR, prefilled with the calculated positive bill total in INR. No QR is displayed when UPI is disabled, the VPA is invalid/blank, or the bill has no positive calculated total.
- UPI settings are persisted locally in browser localStorage. QR payload generation is performed in the browser; no student data is sent to a QR API.
- Added the pinned QRCode.js 1.0.0 browser library from jsDelivr. Initial loading of this library requires network access; after it has been cached by the browser, availability while offline depends on the browser's cache behavior.
- A UPI QR initiates a payment request only; the app does not verify payment receipt.
- Bumped service-worker cache to school-demand-bill-v52-upi-compact.


Version 53 — Responsive Bill Output Settings:
- Fixed the Bill output settings panel being constrained to a 220px column, which caused labels and controls to wrap into narrow vertical stacks on mobile.
- Settings now use a full-width single-column layout on narrow screens and a balanced two-column layout on wider screens.
- Checkbox labels remain beside their checkboxes, section headings span the available width, and text/select controls use the full available field width.
- UPI ID, payee name, and QR size controls have consistent sizing and spacing.
- No billing calculations, UPI payload logic, import behavior, or print layout was changed.
- Bumped service-worker cache to school-demand-bill-v53-responsive-settings.


Version 54 — UPI QR print-preview fix:
- Fixed the isolated print document dropping QR graphics. The on-screen QR is rendered by QRCode.js into a canvas; cloning a canvas with importNode copies the element but not its drawn pixels.
- The print workflow now converts each rendered UPI QR canvas into a PNG image and inserts it into the corresponding cloned bill before opening print preview.
- Added explicit print-document rules to keep the QR block visible and the image at the configured size.
- UPI payload, student-specific amount, payee, note settings, QR dimensions, bill calculations and page layout are unchanged.
- Bumped service-worker cache to school-demand-bill-v54-upi-print-fix.


Version 55 — UPI QR bill layout:
- Added a semantic bill class only when a valid UPI QR is generated.
- The QR now reserves its full configured height in the bill footer (18/22/26 mm plus label spacing) instead of overflowing into the fee table and payment-deadline area.
- Kept the QR in the bottom-right of the bill and the acknowledgement/signature area on the left.
- Added equivalent constraints to the isolated print document, retaining the v54 canvas-to-PNG print transfer.
- Bills without UPI QR retain their previous layout.
- Bumped service-worker cache to school-demand-bill-v55-qr-layout.

Version 56 — UPI QR overlap correction:
- Adds a bill state class only when a valid UPI QR is present.
- Reclaims the decorative blank fee-table row while QR is enabled.
- Keeps the fee table, payment deadline, and QR footer in non-overlapping vertical flow.
- Prevents the payment row and QR footer from flex-shrinking into each other.
- Applies equivalent constraints to the isolated print document.
- QR remains bottom-right; configured QR size is preserved.
- Bumped service-worker cache to school-demand-bill-v56-qr-no-overlap.

Version 57 — Bottom footer alignment:
- Anchors the Thanks / Issuing Officer footer to the bottom of each bill.
- Keeps the QR in its own right-side footer column.
- Lets the Thanks and signature content use the remaining left-side width without entering the QR column.
- Applies the same footer alignment to the print document.
- Bumped service-worker cache to school-demand-bill-v57-footer-bottom.

Version 58 — Payment deadline wrapping and QR clearance:
- Changes the payment deadline notice into two readable lines: "Please Pay Total Amount" and "till [deadline]".
- Reserves a left-side text column when UPI QR is enabled, keeping the QR column clear.
- Keeps the QR in its dedicated bottom-right footer area.
- Uses the available bill vertical space without allowing the deadline notice to overlap the fee table or QR.
- Applies equivalent rules in the isolated print/PDF document.
- Bumped service-worker cache to school-demand-bill-v58-payline-wrap.

Version 59 — Clean bill content and QR clearance:
- Removed underline rules from student date/name/class/roll dynamic value fields.
- Removed the colored background and border styling from the payment deadline notice.
- Kept the payment notice in a compact two-line layout.
- Reserved a wider safety gap between the payment notice and the UPI QR column.
- Removed the payment deadline underline.
- Applied matching QR column sizing to the print/PDF layout.
- Bumped service-worker cache to school-demand-bill-v59-clean-bill-layout.

Version 60 — Payment notice and UPI QR placement:
- Moved the UPI QR out of the bottom signature/footer row.
- Added a dedicated payment row directly after the fee table.
- Payment instructions occupy the left column and wrap naturally.
- QR code and its caption occupy the right column, aligned to the top of the payment row.
- THANKS and Issuing Officer remain in a separate footer anchored at the bottom of the bill.
- Added matching screen and print/PDF layout rules.
- Bumped service-worker cache to school-demand-bill-v60-pay-qr-after-table.

Version 61 — Fixed bill content allocation:
- Fee table now receives the flexible vertical space between student details and payment section.
- Decorative blank row absorbs unused table space instead of collapsing when UPI QR is enabled.
- Payment instructions and QR remain in a dedicated fixed-height row after the table.
- Thanks / Issuing Officer footer remains anchored at the bottom.
- Dense item lists progressively use tighter table typography to reduce collision risk.
- Matching overrides apply to print/PDF output.
- Service-worker cache bumped to school-demand-bill-v61-fixed-bill-layout.

Version 62 — Bottom-anchored UPI QR layout:
- QR code is anchored at the bottom-right of each bill.
- Payment deadline remains in the left column beside the QR.
- THANKS and Issuing Officer remain in the left column, aligned to the bottom.
- Fee table flexes to occupy the space above the bottom area, ending directly above the QR/payment zone.
- Removed the previous separate payment row between the fee table and footer.
- Applied layout overrides to screen preview and print/PDF.
- Service-worker cache bumped to school-demand-bill-v62-qr-bottom-table-above.

Version 63 — Print layout correction:
- Corrected CSS specificity conflicts between the previous QR/footer layout and the bottom-anchored QR layout.
- QR bottom area now has one consistent fixed height; legacy footer height no longer reserves a second QR-sized region.
- Fee table flexes only into the available space above the payment/QR region.
- Each bill is constrained to its 2x2 A4 grid cell in print output.
- Kept payment deadline and footer in the left column, QR in the bottom-right.
- Service-worker cache bumped to school-demand-bill-v63-print-layout-fix.


## v64 print-layout correction
- The bill now fills its allocated 2×2 A4 grid cell in the isolated print document.
- The fee table takes the available flexible height; the payment/QR zone is reserved at the bottom.
- The UPI QR stays at the bottom-right, directly below the fee table, while payment deadline text and signatures remain in the left column.
- Removed obsolete print rules that prevented the fee table from expanding and caused the bottom section to float upward.
- The blank spacer row no longer draws extra horizontal borders in the print output.


Version 65 updates:
- UPI payment QR uses a provider-independent standard `upi://pay` URI with payee, exact bill amount, INR currency, payment note, and a bill-specific reference.
- Added live UPI VPA format feedback and a clearly identified example (`schoolfees@okaxis`); the example is not a real or verified receiving account. Enter the school's bank-verified UPI ID before enabling real collections.
- QR generation is skipped when the VPA is invalid or the bill total is zero/non-positive.
- Removed provider-specific Secure QR parameters; no merchant category or signature fields are fabricated.
- Updated the service-worker cache name so installed clients can receive this release.


## v67 — Reference-inspired bill layout
- Updated the bill presentation with a structured school header: logo, school identity, and Parent's Copy label.
- Added a compact billing period row showing billing month, bill date, and due date.
- Reorganized student information into a clean details panel.
- Simplified the fee table to serial number, particulars, and a single right-aligned INR amount column.
- Added automatic Indian-numbering amount-in-words text and a net payable amount row.
- Retained dynamic UPI QR generation, student-specific payment details, and the QR/footer area.
- Retained the existing 2×2 bills-per-A4 pagination, import workflows, fee calculations, school settings, and local persistence.
- Updated the service-worker cache name to v67.


## v67 update
- Fee item rows now use zero vertical padding in both screen preview and print output. Horizontal cell padding and table borders are preserved; the total row remains unchanged.


## v68 correction
- Enforced zero top/bottom padding on generated fee item cells, including the dense 7+ item rule and print styles. Horizontal padding and table borders are retained.


v69 update: Fee-item rows now retain their natural content height. The dedicated blank-space row absorbs remaining table height in preview and print, preventing tall gaps between billing items.


v70 update: Default tuition fee label changed to 'Tuition fee'; the billing month is appended automatically, producing labels such as 'Tuition fee (December 2026)'. Existing saved default labels are migrated while custom labels are preserved.


v71 update: Tuition fee descriptions now use abbreviated billing months (for example, Tuition fee (Dec. 2026)). Standard fee-table font size increased slightly from 8.2 pt to 8.5 pt; existing dense-bill adaptive sizing remains in place.


v72 typography hierarchy: Standard fee descriptions and amounts 9 pt; dense bills minimum 8.5 pt; table headings 9.2 pt; net payable 10.5 pt; student details 9.2 pt; payment instructions 8.8 pt. Removed the previous aggressive 7.7–6.2 pt dense-table reductions. Applied to preview and print.
\n\nVersion 73 update:\n- Reduced vertical padding between fee rows while preserving natural row heights.\n- Fee descriptions use medium weight; fee amounts remain bold.\n- Increased emphasis on net payable, amount in words, and due date for parents.\n

Version 74 correction:
- Fee descriptions use medium weight rather than heavy bold; amounts remain bold.
- Reduced vertical padding between fee rows.
- Increased emphasis on net payable, amount in words, and due date.


Version 75 update:
- Restored natural-height fee rows with a dedicated flexible spacer row.
- Kept the total row anchored at the bottom of the fee table.
- Refined bottom typography for amount in words, payment instruction, due date, and footer.
\n\nVersion 76 update:\n- Removed the repeated issue date from the billing information row; issue date remains in the bill header.\n- Kept billing month and payment due date in the billing information row.\n- Removed the repeated due date from the payment instruction; the instruction now reads “Please pay via Cash / UPI before the due date.”\n- Changed displayed dates to DD MMM YYYY (for example, 03 Dec 2026).\n- Preserved the DEMO watermark and existing bill layout.\n
Version 77 update:
- Student panel uses two columns and two stacked rows: Student Name/Father's Name and Class/Section/Roll No.
- Class and Section display together (for example, 5th/A); Section is omitted when blank.
- Added optional Father's Name and Section fields to import mapping and row parsing.
- Added Father's Name and Section to demo student data.
- Bill date in the header is explicitly labelled "Bill Date".
- Preserved date de-duplication, fee table, watermark, QR and overall layout.

Version 78 update:
- Added Sub Total, Concession / Other Deduction, and Net Payable summary rows.
- Each summary label spans the first two columns; amounts remain in the third column.
- Net Payable = Sub Total minus Concession / Deduction (floored at zero).
- Added optional Concession / Deduction import mapping (concession, discount, deduction, fee concession, scholarship).
- Amount in words, QR amount, and zero-bill filtering use net payable.

Version 79 update:
- Added mobile two-finger pinch-to-zoom on the bill preview.
- Added double-tap toggle between 100% and fit-to-width preview.
- Enlarged preview can be panned within a bounded mobile preview viewport.
- Preview-only transform; print/PDF page dimensions and print styles remain unchanged.
- Zoom resets when bills are regenerated.


Version 80 update:
- Replaced the mobile touch-event zoom handler with Pointer Events for more reliable multi-touch detection.
- Disabled browser-native gestures inside the mobile bill preview so pinch gestures are handled by the preview.
- Added one-finger drag panning after zoom and explicit scroll-space sizing for enlarged previews.
- Kept double-tap fit/100% toggle and 55%–275% zoom bounds.
- Updated service-worker cache key to v80.
- Print dimensions and desktop layout remain unchanged.


v81 – Desktop preview zoom
- Added desktop preview zoom controls: zoom in/out, Fit, and 100% reset.
- Added Ctrl+mouse-wheel (or Cmd+wheel) zoom anchored at the pointer.
- Desktop preview supports scrolling in both directions when enlarged.
- Mobile pinch zoom implementation is retained unchanged.
- Zoom transforms affect preview only; print layout remains unchanged.


v83 – Desktop-mode Android touch zoom
- Added touch Pointer Event pinch-to-zoom and one-finger panning to the desktop preview controller.
- Touch handling is selected by pointer type, not viewport width, so Android Chrome's Request desktop site mode still supports finger gestures.
- Desktop zoom toolbar and Ctrl/Cmd + mouse-wheel zoom remain available.
- Kept mobile zoom implementation and A4 print dimensions unchanged.
- Updated service-worker cache to nps-demand-bill-v83-desktop-touch-zoom.


Version 83 fix: moved the desktop zoom handler out of the printDoc.write() string and into the main application document. Restored the print document shell to valid markup. This fixes the visible JavaScript output caused by a prematurely terminated script element.


V88 update: Static bill labels now use a restrained semantic color palette, while dynamic values are black and bold. Print styling follows the same distinction.
