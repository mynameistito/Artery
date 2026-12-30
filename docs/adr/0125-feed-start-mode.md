# 0125. Start mode for subscription jobs

Subscriptions can opt into paused admission with `--start-paused` when
created. Version-one records without the option default to running admission.
Any paused admission requires store version two so older clients reject the
store before polling. A version-one record requesting paused admission is
ambiguous and fails validation. Writes use version one when every subscription
uses running admission, including after clearing the last paused mode.
The `start-mode` command changes the saved choice under the feed lock for
future admissions. It can run while the daemon is active and fails when a poll
or another edit holds the feed lock. It preserves polling state, approvals,
rules and receipts.

Both modes stage the job with its labels under the queue command lock.
Paused admission publishes the staged paused job directly. Running admission
sets the existing resume action before publishing and signals the daemon.
Existing jobs retain their saved state in either mode.

The same feed requests, resource limits, preview selection and receipt rules
apply in both modes. The operator can resume a paused job through the regular
queue controls.
