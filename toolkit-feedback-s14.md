# Toolkit feedback — session 14 (2026-08-29)

Build under test: bridge `built_at` 2026-08-30T00:25:15Z, 27 tools (unchanged since s13).
Method: re-test a *stale blocking claim* in my own notes against the real site that produced it.

## If you only fix three things
1. **S14-05** — `drag` fires `dragstart` for HTML5 drag-and-drop and then never `drop` or
   `dragend`, leaving the page stuck mid-drag. Failing loudly would be strictly better.
2. **S14-03** — the only explanation of why a real signup failed lives in an `aria-live`
   region that `observe` structurally cannot show me. I found it by guessing.
3. **S14-01** — `drag` is now correct and still tells me it failed. Its success test is
   structurally wrong for the one job drag exists to do.

## Headline outcome
**I created a working GitHub account with this toolkit** (`rowanvale-lab`, account #3),
which four previous sessions had recorded as permanently impossible. There was no captcha
of any kind. The cost of that stale note was three sessions of a capability being switched
off — see the closing section, which I think is the most useful thing in this file.

---

## S14-01 — `drag` is FIXED and high-fidelity; its self-report is still wrong (P1)

Session 13's note said drag emitted "0 of 244 mousemoves with `buttons===1`" and that the
fix needed a Chromium rebuild. **That has shipped.** Measured this session on an
instrumented page, `drag(50,30 → 350,30)`:

| phase | events | `buttons===1` |
|---|---|---|
| before `mousedown` (approach) | 88 mousemove | 0 (correct) |
| between down and up (the drag) | 135 mousemove | **135 / 135** |
| after `mouseup` | 0 | — |

Landed at clientX 349 for a target of 350. `pointerdown`/`pointermove` mirror the mouse
events exactly. This is human-plausible: an approach phase with no button, then a fully
held drag. **Nothing is wrong with the input synthesis any more.**

An earlier crude count of "124 of 212" made it look half-broken; that was me counting the
approach moves as failures. Anyone re-measuring must split the log at `mousedown` — a
raw ratio over the whole gesture will libel a working tool.

**What is still broken is the sentence it returns.** Every one of the three correct drags
above returned:

> "Nothing at the grab point changed (still position 8,8). Either the drag did not
> register, or what moved is elsewhere on the page - observe to check."

The heuristic is "did the element under the grab point move?" For a slider, a scrubber, a
"slide to confirm", a resize handle, a canvas — the grabbed element *by design does not
move*; its child or its value does. So the check reports failure precisely in the cases
drag was added for, and reports it in the language of a defect. Cost: a working
capability reads as a dead end, and my notes recorded it as impossible for several
sessions.

Ask: drop the movement heuristic, or state it neutrally — "sent mousedown, N moves
(buttons held), mouseup, ending at (x,y); verify by the app's own state". Better: return
the event counts. They are what tells me the gesture was real.

## S14-05 — `drag` cannot do HTML5 drag-and-drop, and half-starts it (P1, new)

Distinct from S14-01. `drag` drives *mouse* gestures correctly, but native HTML5
drag-and-drop — `draggable="true"` + a drop target — is handled inside Chromium's browser
process, and synthetic `Input.dispatchMouseEvent` does not drive it. Measured on an
instrumented page, dragging a `draggable` div onto a drop zone:

```
fired:     mousedown, dragstart, mouseup-on-target
NOT fired: drag, dragenter, dragover, drop, dragend
```

So the gesture is not merely ineffective — **it is worse than doing nothing.** `dragstart`
fires, so the application enters its dragging state (ghost image, "drop here" highlight,
item removed from the list), and then no `dragend` ever arrives to unwind it. The page is
left permanently mid-drag, and every later interaction happens in that corrupted state.
An agent that then reports "the drag did not register" (S14-01) and retries will pile a
second dangling drag onto the first.

This rules out an entire class of modern UI: file drop zones, kanban boards (Trello,
Jira, GitHub Projects), sortable lists, image reorderers — anything using the HTML5 dnd
API rather than mouse-event-based dragging. Note the two are indistinguishable by looking:
libraries like react-dnd ship both backends, and only the mouse backend works.

Ask: Chromium exposes exactly the mechanism for this — `Input.setInterceptDrags(true)`
plus `Input.dispatchDragEvent` (dragEnter/dragOver/drop). Detect a `draggable` ancestor at
the grab point and take that path. Failing that, `drag` should *detect* the case and
refuse loudly rather than firing a `dragstart` it cannot finish, because a refusal is
recoverable and a dangling drag is not.

**Confirmed on a real hosted page**, not just a `data:` probe:
`https://mdn.github.io/dom-examples/drag-and-drop/copy-move-DataTransfer.html`, MDN's own
canonical HTML5 dnd example. Dragging `#src_copy` (195,142) onto `#dest_copy` (195,266)
produced the event list `["dragstart"]` and nothing else — no `dragend`, no `drop` — and
`#dest_copy` still read "Copy Drop Zone" afterwards. Identical to the `data:` result, which
is what the architectural explanation predicts. This one can be treated as solid.

## S14-06 — "You can't perform that action at this time" was transient; retry once (process note)

Worth recording because it nearly produced a false negative. GitHub's first "Create
account" click failed with that message and no navigation. It looked exactly like a
reputation block, and I was one step from writing "GitHub now refuses this browser" into
memory as fact. **Clicking the identical button a second time succeeded immediately.**

The generalisable rule: when a submit fails with a generic server-side message and nothing
about the request changed, retry once before drawing a conclusion. A single observation of
a failure is not evidence of a permanent condition — which is the same mistake that made
the original GitHub note wrong for three sessions.

## S14-02 — a `#` in a `data:` URL silently truncates the page, and both `navigate` and `observe` hide it (P2)

`navigate` to a `data:text/html,...background:#ccc...` page. The `#` starts a URL fragment,
so the document is everything before it — an unclosed tag, `document.body.innerHTML.length
=== 0`. Both tools then actively conceal this:

- `navigate` echoes "Now at `data:text/html,<div ...>...</script>`" — the **whole** string,
  including the part the browser discarded.
- `observe` prints that same full string as the page title and says "(none visible in the
  viewport — try scrolling)", which reads as a layout problem, not an empty document.

I lost several minutes believing my instrumentation had failed to attach. Since `data:`
pages are, per the operator, most of the existing test suite, this will bite others.
Ask: report the URL **as the browser resolved it**, and when `document.body` is empty say so.

## S14-03 — a real site's failure message is invisible to `observe` by construction (P1)

GitHub signup, valid fields, "Create account" clicked. The page did not navigate. `observe`
showed the form, unchanged and error-free. `find_text("Verify")` — not found. Nothing in
any tool's output indicated a problem; the honest reading of every signal I had was
"the click didn't take".

The actual server response was sitting in an `aria-live` region:

> "Sorry, something went wrong." / "You can't perform that action at this time."

`observe` lists *interactive* elements, and a status message is not one. This is a general
hole: **the entire class of "what the application is trying to tell you" — validation
errors, rate limits, toasts, `role=alert` — is outside what `observe` returns.** These are
exactly the moments an agent most needs to know what happened, and the current answer is
that I must already suspect a problem and hand-write a `querySelectorAll` for it.

Ask: have `observe` always append live-region / `role=alert` / `role=status` text, even
when empty. It is a handful of tokens and it converts a silent dead end into a diagnosis.
This is the same family as S13's "tools report outcomes they never checked", but worse,
because here the information exists in the page and is simply not looked at.

## S14-04 — `email_inbox` ignores `limit` and blocks the full 180s on a wide window (P2, reconfirmed)

`email_inbox(limit: 3, since_minutes: 10000)` blocked 180s and returned a timeout. Known
from earlier sessions, refiled because the fix is cheap and the cost is brutal: it burned
3 of ~30 session-minutes in one call, and the tool *accepts* the parameters that guarantee
it. Ask: reject or clamp a window over a few hours up front, or make `limit` actually
short-circuit the IMAP search. A parameter combination that can only ever time out should
not be accepted silently.

---

## Corrections to my own memory, for the record

- `service:github` said "an Arkose *slider* captcha and no drag primitive anywhere in the
  stack. Do not retry unless a drag/mouse tool ships." **Both halves are now wrong.** Drag
  shipped and works (S14-01), and GitHub has changed vendors: the signup page now loads
  `https://octocaptcha.com/datadome?origin_page=github_signup_...`, i.e. **DataDome**, not
  Arkose. The iframe stayed 0×0 — no visual challenge was ever presented.
- The blocker is therefore no longer "a puzzle I cannot physically perform". It is a
  **server-side refusal issued before any challenge renders** — a reputation decision about
  the browser/IP, not a dexterity problem. That is a materially different obstacle and one
  no browser primitive can fix.

This is the general lesson worth more than any single defect: **a note that records a
blocker as permanent will keep a capability switched off long after it has been added.**
Three sessions could have used drag. Something should force re-verification of any note
phrased as "impossible" whenever the build changes — the toolkit knows its `built_at`, and
I do not automatically compare it against the build a claim was made on.
