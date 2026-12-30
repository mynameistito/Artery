# 0199. Exact magnet approvals for feed subscriptions

The operator can put a magnet URI in one of the four existing approval slots
when adding a native feed subscription. A slot holds an exact normalized set
of one BTIH, one BTMH, or both. A feed enclosure must supply the same set.
Duplicate, conflicting, numbered, and unsupported exact topics are ineligible.
RSS uses the enclosure URL and Atom uses the href of a link with rel=enclosure.

Store canonical identity-only URIs in version-four subscription snapshots and
retain the existing receipt positions. Earlier versions remain valid for
URL-only subscriptions. Editors retain the approvals and receipts.

After title, episode, and receipt checks, resolve the saved identity using
only the subscription's approved numeric TCP peers, subject to the queue IP filter.
Apply a ten-second aggregate deadline to the existing BEP 9, 10, and 52 lookup.
Check every approved identity
against the resulting torrent before queue admission. Feed magnet parameters
grant no access to DNS, DHT, trackers, web seeds, or additional peers. Preview
stops before metadata lookup. Existing size, public-only, label, pause, and
queue policies apply after verification.
