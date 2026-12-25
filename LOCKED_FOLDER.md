# Immich with a physical locked folder

Fork of [immich-app/immich](https://github.com/immich-app/immich) for a Raspberry Pi (arm64). Not affiliated with Immich.

Moving an asset to the locked folder also moves its files, and unlocking moves them back:

| Normal | Locked |
| --- | --- |
| `/data/library/...` | `/data/locked/library/...` |
| `/data/thumbs/...` | `/data/locked/thumbs/...` |
| `/data/encoded-video/...` | `/data/locked/encoded-video/...` |

- The storage template has to be enabled.
- After the first deployment, run *Administration > Job Queues > Storage Template Migration* once for assets that are already locked. It also runs nightly to catch anything that was missed.
- Not covered: people's face thumbnails, external libraries, temporary files of live transcoding, and database backups.
- Before going back to the official image, unlock everything. The official image still shows files in `/data/locked`, but regenerates thumbnails outside of it.

## Best shots in the duplicates dialog

If assets in a duplicate group have a verdict in their metadata, *Utilities > Duplicates* preselects by it instead of by file size. An external tool writes it with `PUT /api/assets/metadata`:

```json
{ "items": [{ "assetId": "...", "key": "best-shot", "value": { "series": "<any id>", "keep": false } }] }
```

An asset is only suggested for deletion if a kept asset of the same series is in the group. Assets without a verdict are kept, and groups without verdicts behave as in the official image.

## New Immich version

```bash
git fetch upstream tag vX.Y.Z
git switch -c locked-folder/vX.Y.Z vX.Y.Z
git cherry-pick <commits of the previous locked-folder branch>
git tag vX.Y.Z-locked.1
git push origin locked-folder/vX.Y.Z vX.Y.Z-locked.1
```

The tag builds `ghcr.io/<owner>/immich-server:vX.Y.Z-locked.1`.
