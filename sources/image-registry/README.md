# image-registry

Backs the OpenShift internal image registry with a persistent volume.

The registry defaults to `emptyDir` storage on clusters with no cloud
object storage, such as bare-metal SNO. With `emptyDir`, every restart of the
registry pod (upgrades, reboots) silently deletes every image pushed to it.
Binary builds (`oc start-build --from-dir`) cannot be re-run from the cluster,
so those images are lost for good.

- `pvc.yaml`: 50Gi RWO claim on `lvms-vg1`, annotated
  `Prune=false,Delete=false` so removing this app never deletes registry
  data. `storageClassName` is immutable once a claim is bound, so a cluster
  with a different StorageClass needs an overlay matching the class its live
  claim was created with.
- `config.yaml`: points the registry at the claim. An RWO volume requires
  `replicas: 1` and `rolloutStrategy: Recreate`.

Gate with `clusters/<cluster>/image-registry.yaml` (`{}` for defaults).
