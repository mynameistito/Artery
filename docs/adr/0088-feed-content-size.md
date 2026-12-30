# 0088. Subscription content size bounds

Subscriptions can set inclusive minimum and maximum content sizes in bytes.
Version-one records that omit the bounds remain unrestricted by size rules.
The offline size command replaces both bounds under the existing feed lock
and preserves approvals, title filters, receipts and pause state.

Poll applies size rules after parsing metainfo from the exact approved
enclosure. Size is the sum of non-padding file lengths. The existing 1 GiB
image ceiling still includes alignment and padding. Feed attributes and HTTP
headers carry no authority over the content-size decision.

A size mismatch counts as a refusal and leaves the receipt untouched so
later polls can apply edited bounds or changed metainfo. Existing permanent
refusals retain their receipt behavior. Preview reports candidates after
title, enclosure and receipt selection and makes no enclosure requests.
