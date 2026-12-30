# 0059. Scope provider searches to selected Torznab categories

An operator may configure up to 16 positive 32-bit category IDs for each search provider. Send them in order in one `cat` query parameter. Existing records and empty lists retain the ordinary search request. Reject duplicate or out-of-range IDs before opening a connection. The provider interprets these categories. Artery continues to validate every returned item with its public magnet and response limits.

The wire format follows the [Torznab generic search specification](https://github.com/torznab/torznab.github.io/blob/17f92552e0abff9798154af569a219c669b29015/spec-1.3-draft/_sources/torznab/Specification-v1.3.rst.txt).
