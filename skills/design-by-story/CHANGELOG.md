# Changelog

## 1.5
- Keep stories small: one capability, about 3 ACs and one or two feature keys per story. Splits are proposed when stories are checked; drafted stories start small.
- The design base repository and tracker integration are optional; the skill works fully without them.
- Removed the in-prototype tracker controls (Sync button and points picker, `TRACKER_SYNC`, `POINTS_SCALE`). They fail when an organisation sets connector tools to "Needs approval", and they add an unreviewed write path.
- New guidance: syncing, merging, setting points and creating tickets happen in the chat. The prototype keeps a read-only ticket link and the points from the last sync.

## 1.4
- ACs describe behaviour, not design (no control names, layout or exact copy), in plain words (ELI5). Replaces the "exact copy" rule.
- Persona: ask for the user's real role and use it in every story.
- The first story starts on the page where the flow begins.
- Changing the design base: ask Claude; editing `DESIGN_BASE` alone only relabels.
- Tracker: "Sync and merge" procedure (read, merge team edits, update behaviour, push); ticket titles carry the story number; flag closed items.
- Optional tracker controls in the template (`TRACKER_SYNC`): a Sync button (read only) and a Fibonacci points picker that writes points then syncs back, via the `mcp` capability.
- Previous / next story buttons beside the selector, with Alt+← / Alt+→.
- Spec: start-up timing and one-line-comment gotchas.

## 1.3
- Design base from a repository: optional, configurable `DESIGN_BASE` (repo, branch, commit, files read), shown in the top bar.
- What to read from the repo: entry point, theme tokens, copy, components, rules. Differences from the stories are raised, not added.
- Verify step checks entry point, copy and limits against the repo.

## 1.2
- Acceptance criteria: "when" only for actions (Given…then otherwise), shorter wording, shared Given text so related ACs group.
- Story panel: As a / I can / So that rows, one card per Given with When and Then lines, folded notes with counts.
- New `changes` field for removed, moved and split ACs; assumptions keep only facts.
- Stories build up in order: each story lists what it `adds`; `BUILD_ORDER` works out the rest.
- Tracker: ACs written in the same grouped shape; description shorter than 200 characters.

## 1.1
- Stories build up in order: regions, options and copy from later stories stay hidden.
- Rules, not examples, in ACs; ACs only about what's observable in the story.
- Matching existing designs; several data cases in one story; moving ACs between stories.
- Working with a tracker (Azure DevOps, Jira): read first, field mapping, story points, prototype links.
- Template: `overflow: clip` frame, re-entrant render guard, fixed toasts, sticky dialogs, `points` and `tracker` fields, plain-hash links.
- Simulated loading, paging and errors when ACs need them.

## 1.0
- First version.
