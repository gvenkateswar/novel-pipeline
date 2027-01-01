# Ten Days Out v5: standing brief for every chapter agent (orchestrator, Dec 31, 2026)

Book folder: `books/ten-days-out/`. The book was re-outlined on Dec 31, 2026 and the author approved it.

## Order of authority
1. Finished text: `chapters/chapter-NN/final.md` (or `draft.md` where a chapter is still in the pipeline).
2. `outline.md` (approved v5, 16 chapters): the chapter entry, "The people", "Who knows what, day by day", "Clue list and fairness", "Secret map", "Calendar", "Audit index", "Notes for the next agents".
3. `reviews/bible-update-v5.md` and `planner-notes-v5.md`.
4. `story-bible.md` for everything the above do not change: voices, syntax profiles, style samples, World rules, HEAT RULES, numbers, motif caps (with `motif-caps.txt` overrides).
5. `continuity-log.md`.
A disagreement between the bible and the outline or update list is never a finding; the outline wins.

## Old text to reuse
The previous draft is archived in `chapters-v4-r1/` (old chapter numbers). The outline's "Renumbering" table says where each keep-list scene and line now lives. Beat sheets mark lines to carry over; carry them word for word or as near as the new situation allows.

## The author's rules (he listens by text to speech)
- Every plot-critical fact is said in plain words, and the viewpoint character reacts at its true size. It is restated once in the next scene if the plot turns on it.
- Romantic interest is obvious in every chapter: flirting, wanting, or arguing that turns into flirting.
- The story moves: an event on the page in every scene. No recap, no logistics scene, no offstage-news scene, never two talk-only scenes in a row. No summary of what just happened at the top of a scene or chapter.
- No conflict between the leads that one honest talk would fix. They ask each other things.
- Few boat or police terms; each clear from context the first time.
- No contrast constructions in prose or dialogue ("it wasn't X, it was Y"; "not X but Y"; "not just X").
- Beth's father (Alton) never appears inside a kiss or a love scene.
- Dane is good at his job on the page. He wins some arguments and does his share of the rescuing.
- Four open-door love scenes (Ch 04, 06, 09, 15): full length, sensory, close point of view, each built differently, each changing what one of them will now do.
- Humor: Dane in long self-mocking sentences; Beth in dry short verdicts. Keep the two voices apart.
- Vary scene and chapter endings. Do not end every scene on a short punchy line.
- Nobody decides or hints which of Tess, Russ, Walt or Joan told Mercer the hour. All four stay possible to the last page.
- Length: hold each chapter to its target (the book is near its ceiling).

## Replies to the orchestrator
Short: a few lines, problems first.

## Pipeline steps (the orchestrator names the step and the chapter NN; files are in `chapters/chapter-NN/`)
Every step: read this brief and `planner-notes-v5.md` first; prose files hold prose only; run `wc -w` if you have a shell and report the number; never grow a chapter past its target plus 6%; keep every plant and "Must be said on the page" line from `beats.md`.
- **Draft** (prose-writer): from `beats.md` → `draft.md`. Aim 3% under the chapter target. Read the chapter before it (its `final.md`, else the newest of `draft-dialogue.md`, `draft-revised.md`, `draft.md`), Ch 01's final for the settled voice, the chapter's `outline.md` entry, and the bible's voices, samples and rules. Heading: "# Chapter <Number in words>: <Title>", then the point-of-view name in bold.
- **Continuity** (continuity-checker, chapter mode): newest draft against all earlier chapters (newest file of each), the outline entry and day tables, `beats.md`. Problems only → `issues.md`. Include: each plant and must-say line present or missing; contrast constructions; plot-critical facts not in plain words; anything that makes Dane look careless; Beth's father inside a love scene; any hint of which islander told Mercer the hour.
- **Revision** (prose-writer): fix every MUST-FIX and each SHOULD-FIX a line can fix, flagged passages only → `draft-revised.md`. If the orchestrator gives a word ceiling, trim to it in the same pass.
- **Dialogue** (dialogue-doctor): `draft-revised.md` → `draft-dialogue.md`, notes → `dialogue-log.md`. Not longer than the input.
- **Voice** (voice-editor): `draft-dialogue.md` → `final.md`, notes → `edit-log.md`. Cut glosses and restated facts first; at most one scene ends on a short punchy line; run `python3 tools/audit.py books/ten-days-out` from the repo root and fix what it flags in this chapter (three contrast flags in Ch 02 are known false matches).
- **Cold read** (cold-reader) and **plain read** (plain-reader): read only `chapters/chapter-01/final.md` up to this chapter's `final.md`, in order (where an earlier chapter has no `final.md` yet, the orchestrator names the file). Nothing else in the repo. Report on this chapter → `reader-notes.md` / `plain-reader-notes.md`. Say whether the chapter felt like one already read.
