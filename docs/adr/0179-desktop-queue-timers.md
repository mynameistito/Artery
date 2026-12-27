# 0179. Edit queue seeding timers in desktop Preferences

## Decision

Add a Queue seeding timers editor to native Preferences. Both fields accept
whole minutes through 525600. The value -1 turns a timer off, and 0 takes
effect immediately when the timer applies. Public jobs inherit each timer
through the job, category, ancestor category and queue settings described in
[ADR 0178](0178-category-seeding-timers.md).

Read the settings with the desktop queue snapshot. Submit both fields on the
desktop worker with the observed queue root, timer values and generation.
Compare the observed values with the current record under the command lock
before replacing the pair. Preserve category rules and use the publication
protocol in [ADR 0170](0170-queue-share-defaults.md).

Retain drafts when the settings change or become unavailable. Require an
explicit reload for review before a subsequent save. Keep the editor and its
keyboard focus available while the worker handles the request.
