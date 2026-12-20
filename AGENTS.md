> **Session Startup:** Before making any changes, always check for a PLAN.md file in the project root. If it exists and has uncompleted items, read it and follow it as your instructions. If it is empty or marked completed, ignore it and ask what to work on next.
>
> **Keeping PLAN.md updated:** Whenever we plan a new change, feature, or fix, write the intended changes and their full specs into `PLAN.md` (setting **Status** to `In Progress` with unchecked `[ ]` items) before or as work begins so I can pick up seamlessly in a new chat or AI. Update specs as decisions change, check off `[x]` items as they finish, and mark `PLAN.md` **Completed** once all items are done.

# Start here (for any AI assistant)

This file (`AGENTS.md`) is the single AI source of truth for all project rules, context, decisions, and status; `CLAUDE.md` just points here. Read this file first, and keep it current.

This repo is Steve's retirement-planning web apps, live at https://autodax.github.io/money/ (GitHub Pages, public; moved here from `autodax.github.io` on Nov 23, 2026). They run entirely in the browser; nothing is sent anywhere. Saved entries live in browser storage for `autodax.github.io` (the iPhone home-screen app has its own separate storage).

## Ground rules

- **Public repo.** Never put personal details in it: no addresses, account numbers, balances, salary, tokens. Test data in `tests/` is made up. Keep it that way. Personal figures belong only in saved entries on Steve's devices.
- **Stack & preview rules:** HTML/CSS/JS only—no frameworks and no npm dependencies or packages (including Express). Keep `package.json` dependency-free, and use only Node's built-in `http` module in a minimal `server.js` when a local preview server is needed. Projects should not require a build step to be visible as working web apps from a browser (keep `index.html` and app HTML files built and committed).
- **How Steve likes to work:** Steve is not a GitHub expert and prefers not to read code. Explain every change in plain language: what he'll see and do. Do not paste code into replies.
- **Questions & confirmations:** Always ask choice or confirmation questions in multiple-choice format with a free-response option using the popup dialog (`ask_question`, which adds an "Other" free-response field automatically) — do not ask choice or confirmation questions in plain text. (Open-ended questions can be plain text.)
- He uses an iPhone (Safari and home-screen web apps) and a Mac. Both must work. The iPhone-only tweaks (115% scale, locked viewport `minimum-scale=1`, no sideways panning) must not change the Mac layout.
- **Visual choices & previews:** When a choice is visual (icons, layouts, colors), show mock-ups / a few options side by side and get his pick before applying them to the live app. When asked for a preview, always show it in the preview pane instead of giving a link to an HTML file. Store any mock-ups or preview/tuning tools in `tools/` so they sync to GitHub without appearing in the live app.
- **Bug reports:** If Steve reports a bug with a screenshot, find the root cause rather than patching symptoms.
- **Update & push flow:** Do the work and test it. Whenever changes are ready to commit/push, always call the multiple-choice popup (`ask_question`) with clickable **Push** / **Make tweaks** buttons (and free-response) — never skip it, and wait for Steve's click before pushing to GitHub. End every update report with the current build time, and tell him what to do to see it:
  Mac: "reload the page". iPhone: "swipe the app away and reopen it".
- **Wizard update icon:** Every Wizard has a solid theme-matched icon right after the year pill (`WIZ_ICON` in `wizardYYYY.html`). Whenever you push an update to the Wizard, advance `WIZ_ICON` to the next icon in the cycle (`hat` → `wand` → `orb` → `book` → `owl` → `celestial` → `potion` → `staff` → `hat`, i.e., Wizard Hat, Magic Wand, Crystal Ball, Spellbook, Owl, Moon & Star, Potion Flask, Wizard Staff) across all updated Wizard files, and tell Steve which icon was just pushed so he can tell at a glance that the new version loaded.
- **Git & `.gitignore`:** Before pushing: `git fetch` and rebase onto `origin/main` (other assistants push here too). Commit messages in plain language, describing what changed for him, and end with the co-author and session trailer lines your tooling asks for. Keep `.gitignore` excluding local context/screenshot files (`_reference/`, `screenshots/`, `Screenshot*.png`, `Screen Shot*.png`, `IMG_*`, `.DS_Store`) as well as preview wrapper files (`package-lock.json`, `node_modules/`).
- Update this `AGENTS.md` and, if the rules or tests change, `tests/`, in the same commit whenever behavior, a decision, or a quirk changes. Record only decisions Steve actually stated as decisions. Remove anything that is no longer true.

## How the pieces fit

- There is one file per tool per tax year (`2026`, `2027`, `2028`), each with a "how this file is organized" comment near the top of its script. No build step, no shared code files: **each file is self-contained, and the tax engine is copied into the Wizard, the Roth planner, and the tax estimator.** A change to tax logic or tax figures has to be made in every copy and in every year it applies to, then tested so they still agree.
  - `wizard2026.html`, `wizard2027.html`, `wizard2028.html`: Retirement Planning Wizard (strings accounts, Social Security and wages, taxes, Roth conversions, spending, and "Actions in brief" with calendar events; carries a plan forward to the next year's file).
  - `roth2026.html`, `roth2027.html`, `roth2028.html`: Roth Conversion Planner (same tax engine as the Wizard).
  - `tax2026.html`, `tax2027.html`, `tax2028.html`: Federal Tax Estimator, single filer.
  - `spend2026.html`, `spend2027.html`, `spend2028.html`: "What to Withdraw This Year" calculator.
  - `index.html`, `wizard.html`, `roth.html`, `spend.html`: forward to the 2026 versions (`index.html` and `wizard.html` → `wizard2026.html`, `roth.html` → `roth2026.html`, `spend.html` → `spend2026.html`).
- The Wizard (`yr` = the current year) plans the *next* year: Roth contributions, extra withholding, the Roth conversion, spending. Its plan page links to the other tools with entries packed after `#` using full `https://autodax.github.io/money/...` URLs. The "next year's tax" link goes to `tax${min(next year, 2028)}.html` (raise `2028` when `*2029` exists).
- Entries are saved in `localStorage` (`rpwState`) and in the link (`#z=...`). Carrying a plan to the next year's Wizard clears the year-specific entries listed in the carry-forward code.
- The Wizard and the Roth planner must reach the same conversion for the same strategy (`tests/compare.js`).
- Dates: yearly check-in is Dec 15. Nine-month academic pay (19.5 pay periods: biweekly checks during the academic year, small prorated start/end checks) is built in. Last work year is 2028 (paychecks end Fri May 26, 2028).

## When something must be updated

- **New tax figures** (IRS brackets, standard deduction, etc. in Oct–Nov; Social Security wage base in Oct; Medicare premiums and IRMAA tiers about mid-Nov): edit the `TAX FIGURES` block in each file for that year, keep them identical across Wizard, planner, and estimator, and remove the yellow placeholder notice on 2028 files once real figures are in.
- **A new tax year:** copy the newest year's files to the new year, change the year in each, and raise the `min(next year, 2028)` cap in the Wizard.

## Testing (needs Node and Playwright; run from the repo root)

- `node tests/errors.js`: opens every page and lists script errors.
- `node tests/compare.js wizard2027.html` (also `2026`, `2028`): runs 32 strategy cases and checks rules, cash flow balance, plan text, and Wizard-vs-Roth planner agreement. Expect 0 failing, except one known knife-edge case on 2028 (`level rtgt=40000&tbrk=24` with chosen spending: Wizard's repeat-until-stable sizing can land one `$500` step—`49,500` vs `50,000`—below the planner).
- `node tests/compare-level.js wizard2027.html`: "level" strategy at several ceilings.
- `node tests/plan-text.js qtr wizard2027.html "&skg=40000"`: prints plan text for a made-up last-year case.
- `node tests/leave-payout.js`: checks the leave-payout box shows only in the last work year.
- Check layout at phone width (`402 × 874`) and desktop width. Real iPhone Safari can't be tested in a sandbox; Steve checks on his phone.

## Wording of text Steve reads in the apps

- First person, as if Steve is writing his own plan: "my last paycheck", "I set payroll to...".
- Short, plain imperatives for actions ("Pay $2,292 on Apr 15"). Dollar amounts rounded, with commas.
- Years in parentheses after labels, e.g. "Roth conversion (2027)". Capitalize "Step 2" and "Wizard".
- Curly quotes and apostrophes. No hover tooltips (they don't work on a phone); put help text on the page.
- Bold for status labels. Page font is Literata.
- Say "Oracle HR" for extra paycheck withholding at USF (not a W-4).
- Money-math wording should state what is and isn't included, and avoid jargon he hasn't used.

## Status, decisions, and design details

- **Yearly check-in date:** Dec 15 (`lastNov()` in Wizard), chosen by Steve. Fidelity only requires Roth conversions by Dec 31.
- **Paying next year's tax (Wizard, Step 3):** Setting `tpm`: quarterly estimated payments (default), extra paycheck withholding, or both (`wper` per full paycheck for "both"). Applies to next year's tax only. Extra withholding `E` lowers take-home pay so monthly transfers rise (`fund(E)` in `compute()`). Plan adds a Dec 15 reminder in the following year to adjust or reset Oracle HR to `$0`; withholding-only mode also shows the safe-harbor minimum.
- **Withholding on nine-month pay:** Payroll projects each check across 26 periods, over-withholding by ~$3,000 on $138k over ~19.5 periods. Wizard uses `payrollWH`; tax estimators have "Paychecks in the year" (`npay`, blank = 26).
- **2028 placeholder files (built Nov 20, 2026):** 2027 figures bumped ~2.5% (Medicare 3.5%), marked with a yellow notice until official figures arrive in Oct–Nov 2027. In 2027 Wizard for 2028 (<12 pay periods = spring-only year): paychecks Jan through late May, small monthly transfer Jan–May and full transfer from June, no mid-Aug check.
- **Health insurance before Medicare (Step 2):** `him` monthly premium in today's dollars (default `$813.46`), `hisy` (`2028`), `hism` (`August`) — paid from start month through Oct of the year Steve turns 65 (Medicare starts Nov), included in `runYears` across Wizards and Roth planners and carried forward.
- **Print / Save PDF:** All three Wizards have `@media print` light-theme styles and a **Print / Save PDF** button under **Keep a record** on Step 5.
- **Leave payout (Step 2, last work year only):** `skg` gross, `skd` pre-tax deductions (blank = 3% retirement-plan), `skw` federal tax withheld (blank = 22% of `skg - skd`); typing `0` overrides. Social Security/Medicare (`R.sk.f`) taken from full payout; net cash enters checking via `xMonths`.
- **Medicare figures:** 2027 Part B (`$209.40`) and IRMAA tiers (`$112k / $141k / $177k / $212k / $500k`) are official CMS figures (Nov 17, 2026) in all 2027 files (2026 Wizard uses them for next year's 2027 line only).
- **"Even out" conversion sizing:** Without a chosen spending amount, sizes conversion at safe spending ("This plan" in the long-range check table), matching across Wizard and Roth planner.
