# 0213. Review saved Torznab results in the desktop

The operator enters a local path and explicitly loads a saved Torznab RSS
response containing public releases. On Windows, enter an absolute drive
path on a fixed local volume, with trusted parent directories. Before
opening the file, the worker checks the drive root using the read-only
Windows `GetDriveTypeW` query. An unknown or mapped drive fails closed.
Changing the path clears the previous results and selection. The worker opens a
regular, single-link file without following the final symlink and reads at
most the shared 256 KiB search limit. The shared parser applies its item,
token and depth limits and omits marked-private and conflicting results.

The desktop keeps the results in memory and shows titles, reported seeders and
sizes. Filtering, sorting, paging and selecting a result are local actions.
Review opens a fresh magnet intake draft with only validated BEP 9 exact
topics. The operator must know the release is public before authorizing
lookup because a magnet cannot establish that property. The existing intake
requires operator-entered peer or discovery settings and verifies public
metainfo before admission. Import and review make no provider requests or queue writes.
