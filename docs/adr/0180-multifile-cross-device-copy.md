# Copy verified multi-file payload images across Linux devices

Extend [ADR 0174](0174-offline-cross-mount-payload-copy.md) to the same public
completed image layouts as [ADR 0149](0149-contiguous-payload-moves.md) and
[ADR 0160](0160-padded-payload-moves.md). The destination is one packed
regular file. Completion export can materialize the logical directory tree.

Use the same layout check for a new copy, a retry and cancellation. Copy
the full backing length in bounded chunks and use that length for the
destination capacity check and durable records. For v2-only jobs, verified
progress still counts only peer payload bytes.

Use the existing relocation verifier at every copy verification point. It
rehashes pieces and independently checks explicit padding and implicit
alignment gaps for zero bytes. A retry copies from the verified source
without changing its layout. A published image must pass verification before
the original can be removed or a receipt can be sealed.

Keep the existing version 2 copy journal, stage identity, no-replace
publication, directory barriers and cancellation rules. The operation
requires the same private directories, stable mounts and supported local
Linux filesystems on distinct devices as ADR 0174. Process interruption
tests cannot establish power-loss durability.
