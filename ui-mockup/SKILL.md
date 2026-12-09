---
name: ui-mockup
description: Build and show UI so the user can judge it — design options built from directions, PNG boards and close-ups rendered in a headless browser, live labs with a shared control panel for tuning values (presets for tokens, stress data, copy and motion), a synced scrubber for comparing options that differ over time (intros, transitions), a before/after slider, a zoomable canvas of every screen with labeled flow lines, phone frames with safe-area controls, shareable Artifacts, inline visuals, Figma, and files (HTML, SVG, PDF). Use whenever options, a design, a fix, or a mock needs to be seen rather than described; other skills (ui-direction, ui-review, ui-review-deep, ui-codify, ui-copy) call it to present their work.
---

# ui-mockup

The one place that builds mocks and decides how UI gets shown. Pick the format by what the user needs to do with it, build it, look at it yourself, then send it.

| The user needs to… | Format | How |
|---|---|---|
| Compare options, or see a fix before and after | PNG board (default) | [modes/board.md](modes/board.md) |
| Approve a list of fixes (yes/no per fix) | Fix-approval board: Now vs Proposed, numbered fixes | [modes/board.md](modes/board.md) |
| Judge a small detail (an icon, an outline, a number) | 2x close-up | [modes/board.md](modes/board.md) |
| Compare options that differ over time (an intro, a transition, a loading sequence) | Synced scrubber: every option on one timeline, with key moments and durations marked | [modes/lab.md](modes/lab.md#synced-scrubber) |
| Tune anything live: find the right numbers, tune tokens or motion, break it with extreme data, edit wording in place | Lab (custom controls, or the tokens, stress data, copy and motion presets) | [modes/lab.md](modes/lab.md) |
| Spot what changed between two versions | Before/after slider | [modes/compare.md](modes/compare.md) |
| Check a phone layout: safe areas, notches, exact fidelity, or the app can't run | Phone frame | [modes/phone-frame.md](modes/phone-frame.md) |
| Share it, come back to it, or view it on a phone | Artifact | [modes/share.md](modes/share.md) |
| See every screen of a flow at once and critique by label | Canvas: one zoomable Artifact, every screen labeled, flows drawn as labeled lines | [modes/canvas.md](modes/canvas.md) |
| Understand a flow or structure, not a finished look | Inline visual | [modes/share.md](modes/share.md) |
| Have it in Figma, or as a file to keep | Figma, HTML, SVG, PDF | [modes/share.md](modes/share.md) |

Modes combine: a lab inside a phone frame, A/B on any lab. See [MIXING.md](MIXING.md).

## Building options from directions
`ui-direction` calls this with directions in words (name, axis, a few lines, any aesthetic), the inventory path, and explore or refine. Build them as mocks; options stay on boards for viewing.
- **Explore (default):** 2 to 3 rough options. Builders run on a faster model (`model: "sonnet"` on the Agent call) and are told: one pass, no polishing, do NOT screenshot or verify your own work, report in under 60 words. About 2 minutes per option; the job is to show a direction, not finish it. Rough means unpolished, not cheap: builders still start from the real app's look, photos and logos, so the option looks like the product. Imagery in mocks is real Unsplash photos (cover-cropped), never drawn placeholder shapes. The real look means a fresh screenshot or the current screen code, never saved mocks or brand-book shots, which go stale. Art is different: before drawing any glyph, mark or illustration, reuse the project's approved art (the brand or widget book's paths, icon sets, flame or logo art). When none exists: illustrations, hero art and backgrounds come from `ui-art`, never hand-drawn; a missing icon or glyph is drawn to match the project's icon set.
- **Different ideas, not tweaks.** Each option in a round is its own idea: where it lives, its layout, or what it looks like. Two that differ only in colour, size or wording are one option; replace it. After "boring", "they all suck" or "completely different", the next round reuses no idea already shown (user, 2026-11-04 to 06, four rounds of near-twins).
- **Benchmark screens first.** When the project is modeled on another product (a codified reference or an app the user named), find that product's real screens for this same screen, put them on the board beside the options, and have builders start from them. Reference shots are screenshots from inside the app, full size and sharp, one per app unless asked; never App Store or marketing frames unless the user asks for marketing (user, 2026-11-08 to 16: "i want actuall app ss not the store front ss").
- **Caption every option.** One sentence under each option on a board saying what it is; bare numbers or letters aren't enough.
- **Refine:** only the option the user picked. Full fidelity, strongest model, its own render checks.
- **One check, done once.** Builders never self-verify in Explore. You render everything and run the keep-list check yourself, once.
- **Variants of one thing go to one agent.** When options differ along one dimension (saturation, density, a color, a component state), give a single agent the shared template and have it emit every variant. One agent per option only when options differ in layout or concept.
- **Mocks first, real code only for the pick.** Even inside a locked system, explore as quick HTML mocks built from the project's real tokens (resolve them to plain CSS variables first). Real-code variants are slower, need a device, and hot-reload can wedge mid-build. Only when a mock can't show the difference (real data, real gestures), build variants in code: [GUIDE.md](GUIDE.md) section 7.
- **Every option honors the keep-list.** Signature components appear as themselves, not generic stand-ins. Real content from the product, never lorem ipsum.
- **Taste:** marketing pages follow [GUIDE.md](GUIDE.md) (layout, type, color, imagery, motion, copy). A named look uses its aesthetic: [minimalist](aesthetics/minimalist.md), [high-end](aesthetics/high-end.md), [brutalist](aesthetics/brutalist.md), [scroll-heavy marketing](aesthetics/scroll-marketing.md). App UI inside an established system: plain judgment plus the foundations (it beat both style guides in testing). The project's foundations always win.
- **Banned looks** (the user calls these "AI sloppy"; avoid unless they ask): tiny monospaced small-caps labels with numbered rows and thin-bordered tiles everywhere ("terminal chic" dashboards); cream background + soft serif with color-highlighted numbers, sparkle-icon suggestion chips, and an "insight" sentence atop every card; purple-blue gradients; glassmorphism everywhere. Brief every builder with these bans.
- **Send to the lab:** when the user names an option ("send B to the lab"), open it in a [lab](modes/lab.md).

## Rules
- Build mocks from the project's real tokens, fonts, and content (load `ui-foundations`), starting from the latest approved mock of that screen when there is one.
- **Locked mocks are frozen.** Once the user approves or locks a screen, a later round changes only what they named on it. Keep a locked-decisions list per screen (in the doc that owns it) and read it before every round (user, 2026-11-09 and 11-14: "why did you change the approved mock", "why are you regressing?").
- **Showing the product means its source.** When a page or mock shows the product itself (a phone in a hero, a screen in a feature section), build it from the product's own source code (the app, not a web copy that may have drifted), and check every signature piece against the brand book before showing it. Every word in a mock comes from the app's own strings or the brand book's glossary; check it before sending (user, 2026-10-26: a mock said "4 accounts").
- **Mock data follows the app's logic.** Before mocking a state, read how the code works it out, and brief builders with it. Every number and label in one state must be true together (no "on track" on a frozen week).
- **Settled stays settled.** When the user settles a detail mid-thread (a colour, a shape, an effect, a text treatment), write it into the project's brand book or the doc that owns that component right away. Brief every later round from that doc, and check each render against it before sending.
- **Where mocks live** (user, 2026-11-16: "the mocks are in your hands always, i never want to have to go searching for them manually"). Never in the repo. Drafts stay in the scratchpad. Each mock the user approves, or keeps for later, becomes a row in the project's mocks database (its CLAUDE.md names it; create one in the project's notes tool if there is none). Each row gets: status, feature and platform tags, kind (final, options, lab, board), the PNG as a preview, a live link if published, the date, and the HTML embedded in the row. Once the design is built, or dropped, delete its row. When the user asks for a mock, look it up there yourself, or build it; never send them to find it.
  - **Save on the pick, automatically** (user, 2026-12-08: "you really need to get better at saving and managing mocks automatically"). The moment the user picks or approves an option ("F1 works best", "A is the best look"), add or update its row in that same reply and give the link, unasked.
  - **One row per design.** Each design keeps one row, updated with the latest picked board (replace the preview, note what changed). Rejected rounds stay in the scratchpad, never in the database.
  - **Rows never outlive the design.** When a design is built or replaced, mark or delete its row in the same session and say so in one line.
- Light and dark both, unless the project has one theme.
- Look at every render before sending it. Retake anything that caught a loading state, an overlay, or the wrong screen. For a live page (a lab), check it has rendered in the browser pane at the size the user will view it, not only at a test size.
- Send results as they finish; don't hold a finished option back waiting for a slower one.
- Ask for a pick, plus anything to carry over from the options that lost. For options from `ui-direction`, hand the pick back to it for the direction note.
