# 0152. Explicit episode selection for feeds

Status accepted.

The pinned qBittorrent revision in [UPSTREAM.md](../UPSTREAM.md) supports
season and episode filters over release titles, including closed episode
ranges, open-ended ranges and several title formats. Its separate smart
matching feature tracks previously matched episodes. Artery adopts explicit
closed ranges and defines its own syntax for closed cross-season ranges.

An operator can select a comma-separated list of at most 16 single episodes
or inclusive ranges. Each endpoint is an ASCII `SddEdd` token, with two
decimal digits per component and case-insensitive letters. The upper
endpoint must be at least the lower endpoint in season then episode order.
Empty saved rules disable episode matching. CLI configuration requires an
explicit clear operation.

An eligible title contains exactly one recognized episode token. Only ASCII
space, tab, period, hyphen, underscore and round or square brackets delimit
tokens within a title. The title edges also delimit tokens. Dates, alternate
episode formats, concatenated tokens and titles with multiple recognized
tokens have no episode match. The matcher scans the bounded title and compares
endpoints directly, without expanding ranges.

Episode selection further restricts the exact source, enclosure, title and
approval checks. Preview and poll use the same selection function. Edits keep
the existing enclosure receipts and both pause controls. Store version three
is required while any episode rule is active so earlier readers fail before
polling. After the last rule is cleared, the next store write uses the existing
version rules for paused admission. Every version-three subscription must
carry an explicit episode field, including subscriptions with an empty rule.
Current readers reject active episode rules in older stores and malformed
episode rules in all versions.
