# Photon Europe on NAS-backed storage

Photon serves the prebuilt GraphHopper Europe index on the cluster-only
`photon.photon.svc.cluster.local:2322` service. Dawarich uses it for place
search and reverse geocoding. Kubernetes mounts `192.168.100.40:/volume2/Photon`
at `/photon/data` in the Photon pod. The pod can run on either worker and
takes an exclusive lock on the NAS to protect the index. Run one replica,
or scale to zero during maintenance.

## Before rollout

On 2026-12-23, the existing `/volume2/Immich` mount reported about 297 GiB
available. Allow about 150 GiB for download, extraction and a replacement
index. Check free space and any quota on the new share before the download.

1. The NAS exports `/volume2/Photon` read/write to `10.70.0.0/24`.
   Use `AUTH_SYS` (`sys`) and **Map root to guest**. Leave asynchronous writes
   and connections from non-privileged ports disabled. Give numeric UID/GID
   `9011:9011` write and traverse access on the share itself, including any
   DSM ACLs. The non-root container checks that existing entries under
   `/photon/data` are writable as well.
2. Verify a mount and a temporary-file write from both workers as UID/GID
   `9011:9011`.
3. Publish the approved changes and sync the manual Argo CD `photon` app.
   The initial download and extraction run on the data volume and may take
   hours. Confirm both `/api` and `/reverse` from the cluster using a public
   landmark such as the Grand Place in Brussels. Restart the Photon pod once
   and confirm that it reuses the index and both lookups still work.
   The pod has a 2 GB memory cap and a 768 MiB Java heap ceiling. Check for
   memory kills and slow lookups before connecting Dawarich under that cap.
4. After Photon is ready, sync only the Dawarich Deployment with approval
   for its restart. Confirm its effective Photon provider and test a place
   lookup before processing any existing location history. Backfilling
   history is a separate operation.

## Updates and recovery

The configured GraphHopper URLs pair an archive with its checksum. Unattended
index replacement is disabled. Stage and verify the replacement alongside the
old index, stop Photon, swap directories, and restart and test. Keep the old
index until verification succeeds. Never unpack over the active index.

The index is rebuildable. If Photon is unavailable, revert the Dawarich
provider settings or the Deployment change and sync it separately. Removing the
app in Argo leaves the NAS files in place. A NAS interruption can stall Photon
lookups; check both endpoints when the share returns.
