# 0074. Order queue adoption writes for recovery

An offline adoption holds the queue lease and command lock. Blood 0.0.22 atomically replaces records with `Fs.write_atomic` without flushing them. Piece writes already flush the destination. A recoverable adoption needs a stable marker before the payload replacement and a directory barrier before progress can refer to that payload.

On Linux filesystems that support the required flushes, flush the staged image, durably publish the revision marker, rename the image over the empty queue payload, and flush the job directory. Durably publish status before removing the marker. A failed barrier stops the operation and leaves any already published marker available for retry. Windows retains atomic record replacement and process recovery with payload flushes.

A retry checks the marker against the current paused revision. An empty payload allows a fresh exclusive stage from the selected source. A nonempty payload requires a matching marker and is reopened without following symlinks, rehashed and flushed in place. Previously abandoned stages are left alone. Marker removal needs no additional barrier because a surviving marker permits the same checked retry. Adoption assumes an existing queue and job directory on a private local filesystem with no external writers. Physical power-loss recovery has not been exercised.
