# NewDay v1.9.4 tab scroll: pick-up note

Written Tuesday Dec 15, 2026, about 11:10 PM ET. Status: code is built and pushed on a branch. No PR is open yet, and nothing is merged.

## The problem
On v1.9.3, the tab row was wider than the window below about 711px. Below 683px the whole page scrolled sideways, which pushed the sync status, the version and the ☰ menu off-screen. The cause: the five tabs (about 518px) plus the status, version and ☰ group (about 145px) could not shrink. The old tests only checked 800px and wider.

## What Option A does (the option Joshua picked)
- The five tabs sit in their own strip that scrolls sideways. The scrollbar is hidden. A soft fade shows at an edge only while tabs are hidden past that edge.
- The sync status, version and ☰ stay pinned on the right, so the menu is always reachable.
- Below 700px, the sync text shrinks to just its colored dot. The full text is still in the tooltip (hover or long-press).
- The active tab's outline follows the strip while it scrolls. Picking a tab scrolls that tab into view. If the user scrolls the active tab completely out of sight, the outline falls back to a plain page edge.
- At 720px and wider, the look is the same as v1.9.3. A pixel comparison at 720 and 1024 found only the version label changed (v1.9.3 to v1.9.4).

## Branch and commit
- Branch: v1.9.4-tab-scroll on mini952/newday
- Code commit: cc4b76e, based on main b24d2a7 (v1.9.3)
- A second commit on the same branch adds this note as NOTES-v1.9.4.md.
- Not WIP: all tests pass (see below).

## Files and lines changed (line numbers on the branch)
- app.jsx:
  - Line 4 and lines 88-93: version header and v1.9.4 changelog note.
  - Line 118: APP_VERSION is "1.9.4".
  - Lines 6000-6024: new updateStripEdges helper (edge fades) and TAB_STRIP_CSS (hidden scrollbar, fades, dot-only sync text below 700px).
  - Lines 6025-6075: TabOutline takes stripRef, re-measures on strip scroll, clips the outline at the strip edges, and draws a plain edge when the active tab is fully scrolled out.
  - Lines 6086-6103: tabStripRef and the effect that brings the active tab into view.
  - Lines 6499-6528: the tabs are wrapped in the strip, with the two fade elements.
  - Line 6540: the sync text is wrapped in a span so it can be hidden.
- build.py: title strings say v1.9.4.
- index.html and testrig.html: rebuilt with python3 build.py.
- tests/layout-tabs.test.js: new checks at 360, 414, 600 and 700px; version check now expects v1.9.4.
- tests/toolbar-testmode.test.js: version check now expects v1.9.4.
- README.md and PROJECT_PLAN.md: v1.9.4 noted as on the branch, not merged. The "Current shipped version" line still says v1.9.3, which is correct until merge.

## Test results (all pass, made-up data only)
- dates: 11/11
- toolbar-testmode: 34/34
- layout-tabs: 260/260 (includes the new narrow-width checks)
- filter-skip: 43/43
- The narrow checks confirm: no sideways page scroll, ☰ fully visible, tab row inside the page, the active tab scrolled into view, the outline follows the strip, fades only when needed, and sync text hidden below 700px.
- To run: serve the repo on port 8765 (python3 -m http.server 8765), then run each tests/*.test.js with node. puppeteer-core is installed at /workspace/newday/tools/node_modules, so set NODE_PATH to that folder.

## Screenshots and mockups
- Real build: /workspace/newday/v194-shots/build-360.png, build-414.png, build-700.png, build-1024.png, build-414-scrolled-tagdb.png
- Earlier v1.9.3 shots of the bug: /workspace/newday/v194-shots/tabs-*.png and full-*.png
- Mockups: /workspace/newday/mockups/v194/ (compare-414.png shows Before, Option A and Option B side by side)

## Known caveats
- At 700px, whether the strip needs to scroll depends on the sync text length. With "Local only" it is about 11px short, so "Tag Database" is slightly cut by the fade. With the shorter "Synced" label, all tabs fit.
- The fade is subtle because it fades into the gray background.
- Below 700px the sync text is hidden, so on a touch screen the status words are only in the tooltip.
- The sample data used for screenshots is dated Nov 3, 2026, so the header shows "42 days ago". This is only in the screenshots.
- Page content itself can be tight on very narrow screens (for example, tag chips). That is separate from the tab row.

## Steps left
1. Fetch, and rebase v1.9.4-tab-scroll onto main if main has moved. Rebuild with python3 build.py if app.jsx changes.
2. Re-run all four tests and re-check the screenshots.
3. Open the PR from v1.9.4-tab-scroll to main, with the build screenshots. Do not merge.
4. Joshua reviews and merges.
5. After the merge, check the GitHub Pages deploy and tell Joshua when v1.9.4 is live, with the time in ET.
6. Tell Grok Bot so it can update the Registry.
7. Delete merged branches only with Joshua's yes. Nine older merged branches are still on newday.
