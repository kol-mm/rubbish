# Round two: before / after

## Homepage on the submitted branch

The following captures use commit `8b0e2a4` with upstream `1.20.28`. Both views use the same two works as the original comparisons. They show the current navigation and how the index appears on the public home.

| Viewer | Desktop, 1440 x 900 | Phone, 390 x 844 |
| --- | --- | --- |
| Signed-in member | [Member home](integrated/zh-desktop-home.png) | [Member home](integrated/zh-phone-home.png) |
| Signed-out public reader | [Public home](integrated/zh-desktop-public-home.png) | [Public home](integrated/zh-phone-public-home.png) |

## Original round-two comparison

Matched pairs were taken with the same script, with system Google Chrome driven by Playwright. Each set was taken first thing on a freshly seeded local preview, so the sample content (2 works, 4 threads) and the view counts match. "Before" is `4fe9169` (Margins); "after" is `feat/first-lines` (`a74709b`). Desktop is 1440×900 at 1×; phone is 390×844 at 2× with touch. File names are `<lang>-<width>-<step>`.

## The journey: first screen → open a piece → back

| Step | Desktop EN | Phone EN | Phone ZH |
|---|---|---|---|
| 1 First screen | [before](before/en-desktop-1-home.png) · [after](after/en-desktop-1-home.png) | [before](before/en-phone-1-home.png) · [after](after/en-phone-1-home.png) | [before](before/zh-phone-1-home.png) · [after](after/zh-phone-1-home.png) |
| 2 The piece | [before](before/en-desktop-2-piece.png) · [after](after/en-desktop-2-piece.png) | [before](before/en-phone-2-piece.png) · [after](after/en-phone-2-piece.png) | [before](before/zh-phone-2-piece.png) · [after](after/zh-phone-2-piece.png) |
| 3 Back | [before](before/en-desktop-3-back.png) · [after](after/en-desktop-3-back.png) ("Just read") | [before](before/en-phone-3-back.png) · [after](after/en-phone-3-back.png) | [before](before/zh-phone-3-back.png) · [after](after/zh-phone-3-back.png) |
| 4 Discover | [before](before/en-desktop-4-discover.png) · [after](after/en-desktop-4-discover.png) | [before](before/en-phone-4-discover.png) · [after](after/en-phone-4-discover.png) | [before](before/zh-phone-4-discover.png) · [after](after/zh-phone-4-discover.png) |
| 5 Piece from Discover | [before](before/en-desktop-5-piece-from-discover.png) · [after](after/en-desktop-5-piece-from-discover.png) | [before](before/en-phone-5-piece-from-discover.png) · [after](after/en-phone-5-piece-from-discover.png) | [before](before/zh-phone-5-piece-from-discover.png) · [after](after/zh-phone-5-piece-from-discover.png) |

Desktop ZH: `zh-desktop-*` in both folders.

## Dark mode, guest cover

| | Desktop | Phone |
|---|---|---|
| Home, dark | [before](before/en-desktop-6-home-dark.png) · [after](after/en-desktop-6-home-dark.png) | [before](before/en-phone-6-home-dark.png) · [after](after/en-phone-6-home-dark.png) |
| Overseas guest cover (EN) | [before](before/en-desktop-7-guest-cover.png) · [after](after/en-desktop-7-guest-cover.png) | [before](before/en-phone-7-guest-cover.png) · [after](after/en-phone-7-guest-cover.png) |
| Overseas guest cover (ZH) | [before](before/zh-desktop-7-guest-cover.png) · [after](after/zh-desktop-7-guest-cover.png) | [before](before/zh-phone-7-guest-cover.png) · [after](after/zh-phone-7-guest-cover.png) |

## Known issue 1: essay toolbar at 360 / 390 px

| | EN | ZH |
|---|---|---|
| 360 px | [before](before/toolbar-360-en.png) (Word and PDF preview clipped) · [after](after/toolbar-360-en.png) · [menu](checks/toolbar-menu-360-en.png) | [before](before/toolbar-360-zh.png) (PDF preview clipped) · [after](after/toolbar-360-zh.png) · [menu](checks/toolbar-menu-360-zh.png) |
| 390 px | [before](before/toolbar-390-en.png) (PDF preview clipped) · [after](after/toolbar-390-en.png) · [menu](checks/toolbar-menu-390-en.png) | [before](before/toolbar-390-zh.png) (PDF preview clipped) · [after](after/toolbar-390-zh.png) · [menu](checks/toolbar-menu-390-zh.png) |

## Known issue 2: 101 visible threads on one essay

From the run seeded with 101 threads (`PREVIEW_MANY_THREADS=100` plus the sample thread):

- [desktop: the oldest thread in the margin rail, counter "Margins 101"](checks/many-1-list-desktop.png)
- [desktop: back in context on "I drew both in the margin."](checks/many-2-back-in-context-desktop.png)
- [phone: list under the essay with "Show 47 more"](checks/many-1-list-phone.png)
- [phone: back in context](checks/many-2-back-in-context-phone.png)

## Keyboard

- [focus ring on an opening line, reached by Tab](checks/kb-1-focused-line.png)
- [after Back: "Just read", with focus returned to the same entry](checks/kb-2-back-focus.png)
- [the opening line marked where the reader came in (EN)](checks/journey-en-piece.png) · [ZH](checks/journey-zh-piece.png)
