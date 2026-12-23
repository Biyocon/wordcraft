# The contract between Iqra's chat and WordCraft

For developers. The agent doesn't need this file to do its work.

**Source:** the user's description of Iqra at `main`, commit `743f8a1` (2026-12-23). Iqra's code was not read or run here. Statements marked **tested** were run against WordCraft 0.22.0 (`971dbbeb`) in Chromium, with a test copy of the bridge. Iqra ran WordCraft 0.21.0 at that time.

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
| `find_vaerktoejer` | `soeg` | Up to 12 of `vaerktoej`, `navn`, `findesUnder`, `indstillinger` | Nothing; searches the stored result of `commands()` |
| `laeg_plan` | `trin` (1 to 8) | The user's decision | Nothing |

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
| No answer within 30 s | The outcome is **unknown**. Read again before anything is repeated or stored as rejected |
| The connection is lost | The proposal stays waiting in Convex; its mark finds it in the document after reopening |
| WordCraft isn't drawn (hidden tab) | Calls wait. Keep the proposal waiting; don't send it twice |
| Undo | No tool for the agent. The user undoes in WordCraft or takes an earlier version in Filer |

## Lock while the bridge writes

The user must see that the agent is working, the keyboard must not reach the document, and the lock must open after success, error and timeout alike: put the unlocking in a `finally`.

Open the lock on timeout, but don't treat the change as failed. **Tested:** when the calls that restore the name and tracking are queued together with the change, they also run if the change is late.

## Comparison with today's solution

| Requirement | Iqra today | Status |
|---|---|---|
| Few and clear tools | Four | Meets it |
| No free `request` or `execute` | Fixed methods, `tools.js` checked twice | Meets it |
| Own name per proposal, the user's name restored | Mark per proposal, `keeping()` | Meets it |
| Text shown as tracked changes | Yes | Meets it |
| Rollback of failed steps | `edit.undo` down to the earlier depth | Meets it, except at a full undo list (proposal 2) |
| Lock during a change | `inert` | Not enough (proposal 1) |
| Untracked changes always approved on their own, and marked as untracked | A card with `begrundelse`; "write directly" approves at once | Not met (proposals 3 and 4) |
| Unknown outcome after a timeout | Not described | To be checked |
| A file that can't be stored | Not described | To be checked |

## Proposed changes to the bridge

Four, each with a clear gain. Everything else can stay.

### 1. Move the focus when the document is locked

**Problem (tested):** if the cursor is already in WordCraft, `inert` on the frame doesn't stop the keyboard. Four of four letters typed after `inert` ended up in the document, in both of two attempts. In a proposal they would come under the agent's mark.

**Change:** move the focus out in the same step, for example to a visible "Agenten arbejder" field in the bridge, or call `blur()` on the frame. Give the focus back afterwards.

**Gain (tested):** no letters got through, and the user could go on typing without clicking.

### 2. Don't rely on the undo depth when the list is full

**Problem (tested):** the list stops at 500 steps. A change and a failed step at 500 left the depth at 500, so "undo until the depth is as before" undid nothing, and the damaged text stayed. A text proposal uses about five steps, so a long session can get there.

**Change:** refuse to run steps when `edit.undoHistory` gives a depth close to 500 (for example 480 or more), and ask the user to close and reopen the document.

**Gain:** a failed proposal can't leave half a change behind.

### 3. Let "write directly" stop at commands and deletions

**Problem:** "write directly" approves at once. A single `brug_vaerktoej` needs no plan, so an untracked change can happen without anyone having approved it. That conflicts with the user's decision that such changes are always approved on their own.

**Change:** with "write directly", still ask for approval of `brug_vaerktoej` and `slet`.

**Gain:** what can't be seen in the text has always been seen by a person.

### 4. Let the panel say that a change is not tracked

**Problem (tested):** without the skill, the agent mentioned it in 0 of 18 `brug_vaerktoej` proposals. With the skill it did in 17 of 17, but a model can still forget it.

**Change:** a fixed text on every `brug_vaerktoej` card: "Kan ikke ses under spor ændringer. Kan fortrydes i WordCraft, men fortryd fjerner også det, der er rettet bagefter."

**Gain:** the information is always there and doesn't depend on the model.

## To check in Iqra

These may already be handled. They are questions, not proposals.

- What is stored for a proposal when `window.wordcraft` answers "did not answer within 30 s"?
- What does the user see if Convex can't store the bytes from `wordcraft:save`? WordCraft has by then marked the document as saved (**tested**).
- When `brug_vaerktoej` has both `find` and `placering`, is the text selected, or is the cursor put before or after it? With `references.footnote`, a selection is replaced (**tested**).
- In which order do several `indsaet` at the same place come out?
