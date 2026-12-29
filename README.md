# academy-site
Mofid Academy site deployment for emofidacademy.ir

The owner menu on /home/ links to the Studio and video management pages on the same origin. The exam card opens /Academy-Exam/Admin/ in a separate tab and keeps its independent sign-in.

The shared session module handles device sign-out checks. Publish it together with the account and home entries.

The owner session card opens /?account=sessions on the current domain.

## Studio deployment

Both /learning-studio/academy/ and /learning-studio/academy/admin.html use the same studio-loader.js from mofid-academy/learning-studio. Publish the loader with both versioned entry pages so the right-hand navigation, profile illustrations and course actions stay in sync across domains. Neutral head-and-shoulders icons use a local color palette without requesting an external avatar service. Both Studio panels use the RTL arrow-fill action to resume a course.


## Video administration and mobile home

Publish /videoo/admin.html with portal.mjs, admin-board.mjs and admin-board.css. The overview reads the shared catalog and uses the report-protected video_overview action for unique viewers and watched time. Student playback keeps its existing entry. The mobile home header gives the theme control and account actions separate grid cells.

## Phone layouts

At screen widths up to 640 CSS pixels, the participant and administration entries use the phone styles in /academy-assets/. The Studio skin conditionally imports the phone navigation and course styles for both roles. The exam player and its separate admin iframe load their own styles when the entries rebuild the documents. Keep /Academy-Exam/Admin/phone-board.js with the admin extensions. It delegates to the existing question, results and archive actions. The exam counts use the loaded question bank.

## Studio course handouts

Publish `academy/handout.js` alongside the Studio entry pages and `studio-routing.js`. The browser generates the PDF from authorized course material on demand. Keep course files out of the public site bundle.

## Shared visual assets

Keep `academy-assets/constellation.css` and `academy-assets/constellation.svg` together when mirroring the site. The shared lighting and loading screens use these assets.

Keep the exam stopwatch and bundled Supabase browser module with its license under `academy-assets`. The entry pages preload Pinar VF and the local module. The lighting stylesheet includes the background rules so it can render without a nested stylesheet request.

Keep the shared theme styles, loading screen and transparent stopwatch artwork synchronized with the upstream Academy bundle. The video entry pages preload the local client and Pinar font.

## Academy release checks

Mirror all Studio chunks, including the deferred PDF resources and the worker under pdf/. Test the Persian login, a transient identity lookup failure, and both Studio roles. The player regression test in videoo/tests/watch-regression.test.mjs verifies that watch ranges continue past a saved heartbeat and exclude seeks.

On both hosts, verify that the exam editor reads /Academy-Exam/base.html after route rewriting and shows the published model without uploading a draft.

Verify exam view permission on direct entry and from the Studio and video menus using a restricted colleague account. Confirm that no exam starts during the check.
Check the exam access notice at 390px on both sites.
Use versioned navigation assets after the viewport check.
