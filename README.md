# Native image can't be used as a base: forbidden trusted.overlay.origin xattr

An image built natively and pushed with `rwx image push` fails when it's used as a base through
`rwx-runner image export`, if any task modified a file from a lower layer in place.

```sh
# 1. Build. Note the task ID of `image`.
rwx run .rwx/repro-image.yml --open

# 2. Docker may complain about missing credentials even though ttl.sh is anonymous.
docker login ttl.sh -u anonymous -p anonymous

# 3. Push to the anonymous, short-lived registry.
REF=ttl.sh/rwx-overlay-repro-$(date +%s):1h
rwx image push <image-task-id> --to "$REF"

# 4. Use it as a base.
rwx run .rwx/repro-consume.yml --init ref="$REF" --open
```

Expected: `check` prints `/etc/environment` with `REPRO=1`.

Actual: `~base-run.image` fails with
`layer entry "./etc/environment" carries a forbidden "trusted.overlay.origin" extended attribute.`

Control: change the task to `run: echo "REPRO=1" > /repro.txt` (a new file, no copy-up) and the
image is expected to export fine.

The pushed layers contain overlayfs-internal xattrs (`trusted.overlay.origin`, `impure`, `opaque`,
`uuid`). Any task that runs `apt-get upgrade`, `usermod` and so on hits this, including
`rwx/base`'s own `configure` layer (`/etc/passwd`, `/etc/shadow`, `/etc/.pwd.lock`). Deleting the
file in a later task doesn't help, because the entry stays in the lower layer.
`trusted.overlay.opaque` on directories presumably also needs to become `.wh..wh..opq`.
