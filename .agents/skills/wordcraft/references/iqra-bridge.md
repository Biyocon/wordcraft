# The contract between Iqra's chat and WordCraft

For developers. The agent doesn't need this file to do its work.

**Source:** Iqra's code at `main`, commit `b531e2a` (2026-12-24), read and partly run: its Convex functions in the test environment and its bridge, with WordCraft 0.22.0 (`971dbbeb` and `556a6104`) in Chromium. Statements marked **tested** were run. Iqra uses the build from `971dbbeb`. Its page in the browser was not run here.

## Who does what

| Part | Responsibility | Must not |
|---|---|---|
| Model | Reads the snapshot, calls the four tools | Reach `request` or `execute`, or be told that something is done before it is |
| Convex | Checks calls against the schema and the rules for plans; stores conversations, proposals, decisions and versions | Change the document |
| Chat panel (Iqra's origin) | Shows proposals, takes the user's decision, sends it over the `MessagePort` | Call `window.wordcraft` |
| Bridge (WordCraft's origin) | Checks the place and the command again, shows, approves, rejects, restores | Run a method or a command outside its list |
| WordCraft | Carries out commands | – |

```
Model ─tool call─> Convex ─proposal─> chat panel ─MessagePort─> bridge ─window.wordcraft─> WordCraft
```

## Origin

Iqra and WordCraft have **different** origins, on purpose: scripts on Iqra's origin can read the user's login. The bridge and WordCraft share one origin, which is what makes `window.wordcraft` and WordCraft's `?host=parent` available to the bridge.

**Tested:** a page on another origin got no messages from WordCraft and could not read `window.wordcraft` (blocked by the browser). A bridge on WordCraft's origin, framed by a page on another origin, worked.

## The model's tools

The names and fields are Iqra's and stay as they are. The full schemas are in Iqra's `documentChat.ts`; this is the part a skill relies on.

| Tool | Input | Answer | Becomes in WordCraft |
|---|---|---|---|
| `foreslaa_aendringer` | `aendringer` (1 to 40), `udenforMarkering` | A fixed text that proposals are shown, or an error in Danish | On display: `file.setAuthor` with the proposal's mark, `review.trackChanges` on, `select.range`, then `text.insert`, `text.delete`, `para.style`, `format.*` or `para.align` |
| `brug_vaerktoej` | `afsnit`, `trin` (1 to 10), `begrundelse`, `placering`, `find`, `celle`, `objekt`, `udenforMarkering` | The same | On display: `review.newComment`. On approval: `review.trackChanges` off, `select.range`, one `execute` per step, `review.deleteComment` |
| `foreslaa_logo` | `billede`, `placering`, `bredde_mm`, `sider`, `begrundelse`. Only there when the user has attached a picture | The same | On approval: the picture is put in each header, untracked. What the header holds stays |
| `find_vaerktoejer` | `soeg` | Up to 12 of `vaerktoej`, `navn`, `findesUnder`, `indstillinger` | Nothing; searches the stored result of `commands()` |
| `laeg_plan` | `trin` (1 to 8) | The user's decision | Nothing |

How `brug_vaerktoej` finds the place (**tested**): with `find`, a command that changes text works on the words, and one that puts something in, such as `references.footnote`, works right after them (`placering` `foer`: before them). In a table, `foreslaa_aendringer` takes `celle` without `find`. Several `indsaet` with the same `afsnit` come out in the order they were sent.

Input schema of the step list, as the model sends it:

```json
{
  "type": "object",
  "required": ["afsnit", "trin", "begrundelse"],
  "properties": {
    "afsnit": { "type": "integer", "minimum": 1 },
    "trin": {
      "type": "array", "minItems": 1, "maxItems": 10,
      "items": {
        "type": "object",
        "required": ["vaerktoej", "indstillinger"],
        "properties": {
          "vaerktoej": { "type": "string" },
          "indstillinger": { "type": "object" }
        }
      }
    },
    "begrundelse": { "type": "string" },
    "placering": { "enum": ["efter", "foer", "hele"] },
    "find": { "type": "string" },
    "celle": {
      "type": "object",
      "required": ["raekke", "kolonne"],
      "properties": {
        "raekke": { "type": "integer", "minimum": 1 },
        "kolonne": { "type": "integer", "minimum": 1 },
        "tilRaekke": { "type": "integer" },
        "tilKolonne": { "type": "integer" }
      }
    },
    "objekt": { "type": "integer", "minimum": 1 },
    "udenforMarkering": { "type": "boolean" }
  }
}
```

## The approved list

The model never gets free access to `request` or `execute`. A command must pass three checks:

1. It is in `commands()` of the running version.
2. It passes Iqra's `tools.js`, both when the proposal is shown and when it runs.
3. It is on the skill's list in [commands.md](commands.md). The skill holds this one; the bridge does not.

Iqra's filter works by ribbon tab and lets several hundred commands through. The skill's 50 are the ones that were tested. `request` must stay out of reach in any case: **tested**, `request("format.bold")` runs a command, because WordCraft treats unknown method names as command ids.

## Author name

There is no fixed name. Each proposal gets its own mark, such as `Dokumentagent (qwen3) · forslag 3 · k4f9x2`, and is found again by it.

**Tested:** two agents and the user had changes in one document, each under the right name, when the name was set just before each change and put back after it. The name belongs to the whole session, and WordCraft stores it in the browser. If it is not put back, the user's own changes carry the agent's mark from then on, also the next time.

## Course of a proposal

1. The panel sends the message and a snapshot. The model proposes. Convex checks and stores.
2. The bridge checks that the right document is in front and that the paragraph is unchanged, then shows the proposal.
3. The user approves, rejects, corrects or comments.
4. Approve: `review.accept` on the changes with the mark, or the steps of the command. Then `file.save`, so that the decision and the new version are stored together.
5. Reject: `review.reject`, or the comment is removed.
6. The next message has a new snapshot. Only that shows the model what happened.

| Situation | What must happen |
|---|---|
| A step fails | All steps are rolled back with `edit.undo`. The user is told why |
| The text has changed since | The proposal is refused with an explanation |
| No answer within 30 s | The outcome is **unknown**. Read again before anything is repeated. The approval is stored only together with a save, so the proposal stays waiting |
| Convex refuses the save | The user is told that the file was not saved and can try again. The approvals are kept for the next save |
| The connection is lost | The proposal stays waiting in Convex; its mark finds it in the document after reopening |
| WordCraft isn't drawn (hidden tab) | Calls wait. Keep the proposal waiting; don't send it twice |
| Undo | No tool for the agent. The user undoes in WordCraft or takes an earlier version in Filer |

## Lock while the bridge writes

The user must see that the agent is working, the keyboard must not reach the document, and the lock must open after success, error and timeout alike: put the unlocking in a `finally`.

Open the lock on timeout, but don't treat the change as failed. **Tested:** when the calls that restore the name and tracking are queued together with the change, they also run if the change is late.

## Comparison with today's solution

| Requirement | Iqra today | Status |
|---|---|---|
| Few and clear tools | Four, and `foreslaa_logo` when a picture is attached | Meets it |
| No free `request` or `execute` | Fixed methods, `tools.js` checked twice | Meets it |
| Own name per proposal, the user's name restored | Mark per proposal, `keeping()` | Meets it |
| Text shown as tracked changes | Yes | Meets it |
| Rollback of failed steps | `edit.undo` down to the earlier depth. Refused when fewer than 40 of WordCraft's 500 undo steps are left | Meets it |
| Lock during a change | `inert`, the focus moved out, and key presses dropped | Meets it |
| Untracked changes and deletions always approved on their own | `alwaysAsks`, also with "write directly" | Meets it |
| The user sees that a change isn't tracked | A fixed line on every such card | Meets it |
| Words are not lost when something is put in | The cursor is put beside them (`putsIn`) | Meets it |

The four changes this file proposed on 2026-12-23 are all built. There are no open proposals.

## When WordCraft gets a new build

- New commands reach the agent by ribbon tab. Check whether `putsIn` and `standsAlone` in `tools.js` cover the ones that insert something.
- Run the recipes through the bridge again, and change the commit in the skill.
- From `556a6104` on, `format.clear` on some words leaves the paragraph's style alone.
