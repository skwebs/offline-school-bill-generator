# Desktop branch audit

## Scope reviewed

Reviewed these repository refs:

- `02_fix/desktop-workspace-layout`
- `02_fix/desktop-workspace-layout-2`
- `04_fix/android-chrome-desktop-responsive`
- `main`

The new `Desktop` branch is based on `02_fix/desktop-workspace-layout-2`.

## Findings

1. The two `02_fix/*desktop*` branches are cumulative UI edits to a single, very large `index.html` (about 3.16–3.17 MB). The second branch primarily bumps the service-worker cache from v3 to v4; it does not independently resolve Android desktop-mode sizing.
2. The `04_fix/android-chrome-desktop-responsive` branch is based on a different line of development. Its final CSS patch targets coarse-pointer viewports up to 1100px, which is the right signal for Android Chrome's Request desktop site mode, but it forces both the bottom navigation and print action bar to `left: 8px; right: 8px; width: auto`. That intentionally stretches them across the available viewport and provides no centered maximum-width container.
3. In the v23 workspace CSS on the desktop branch, `.bottom-tabs` uses `width: min(100%, 620px)`, but later Android touch rules replace it with `width: auto` and fixed left/right offsets. The later rule wins in Android desktop mode. This explains why the navigation fills the screen instead of respecting a maximum width.
4. The CSS is layered through multiple appended style blocks (v22, v23 and later touch overrides). Fixes must be applied at the final cascade point, not only to an earlier declaration.
5. The manifest errors in the supplied console are not evidence of a manifest CORS configuration bug. The request is redirected to `vercel.com/sso-api`; the preview deployment is protected by Vercel Authentication/SSO, so the browser receives an authentication response instead of the manifest. Test the public production deployment or disable preview protection for the test deployment.
6. `nps-logo.png` returns 404 in the screenshot. The current repository tree has root-level icons but does not show `assets/nps-logo.png`; the deployed HTML/asset references and repository contents are inconsistent.
7. The console's `Uncaught SyntaxError: Invalid or unexpected token` is reported at `index.html:6035`. The inspected source around that location on `02_fix/desktop-workspace-layout-2` is ordinary JavaScript/template-literal code and does not, by itself, identify the invalid token. The exact deployed HTML must be checked because the preview URL is an SSO-protected deployment and may not correspond to the source ref inspected.
8. The “listener indicated an asynchronous response…” message is commonly emitted by browser extensions. It is not sufficient evidence of an application bug; reproduce in an Incognito window with extensions disabled before treating it as an app defect.

## Required implementation direction

- Keep the desktop workspace centered with a configurable maximum width.
- For coarse-pointer viewports up to the Android desktop-site breakpoint, use compact touch controls without making navigation or action bars full-bleed.
- Apply a shared centered shell to navigation and action bars: `width: min(calc(100% - 16px), var(--workspace-max-width))`; use `left: 50%` and `transform: translateX(-50%)` for fixed positioning.
- Keep the bill preview independently horizontally scrollable; do not let the preview force the application shell wider than the viewport.
- Add `box-sizing: border-box` to the navigation/action containers so padding and borders are included in the width cap.
- Increment the service-worker cache name after the HTML/CSS correction and verify the active controller/cache on Android.
- Resolve the missing logo path and run a syntax check against the exact final HTML before publishing.

## Console triage

| Console message | Classification | Action |
|---|---|---|
| Manifest request redirected to Vercel SSO and blocked by CORS | Deployment access configuration | Test an unprotected deployment or adjust Vercel preview protection |
| `nps-logo.png` 404 | Missing/mismatched asset | Align HTML asset URL and committed file path |
| SyntaxError at `index.html:6035` | Unresolved source/runtime defect | Inspect exact deployed source and run parser validation |
| Async listener response channel closed | Likely extension noise | Reproduce with extensions disabled |

This audit is a diagnosis, not a claim that the runtime syntax error has already been repaired.
