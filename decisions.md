# Design decisions

## What belongs on paper?

A two-page fixed list left too little flexibility for general contracting. Open lines accommodated unusual work, but the owner still needed reminders during a walk-through. A kitchen-and-bath version helped test the layout. A practice run with a photographed handwritten estimate helped expose the difficulty of translating field notes.

The general form combines numbered rooms with construction stages. The owner can circle multiple rooms once for shared work. During drafting, the reviewer expands those references into names and sets aside anything illegible. Only the owner can resolve an ambiguous mark.

## What should software be allowed to decide?

The original voice proposal separated responsibilities across five stages. These remain design notes.

| Stage | Proposed responsibility |
|---|---|
| Capture | Copy a phone recording from a limited-access Drive folder to a private archive and log the copy. |
| Transcribe | Isolate transcription behind one replaceable function. |
| Extract | Return structured JSON with a verbatim source excerpt for each item. Leave absent values empty. |
| Validate | Check source excerpts in code, calculate totals separately and block unresolved exceptions. |
| Review | Share a draft only with the designated reviewer. Accept revisions in an authenticated system-started thread and preserve prior versions. |

An excerpt can exist in a transcript while the extracted action is wrong. For example, “leave the trim” contains the word “trim” but gives no authority to replace it. The reviewer still needs to compare the action with its source.

## What remains open?

Confirm the final wording and applicable bid requirements with the owner. Decide whether a photographed checklist warrants automated extraction after more field trials. If automation proceeds, replace the line-price requirement and repeat the validation exercises against the new pricing model. Keep customer contact outside the initial automated workflow.
