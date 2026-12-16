# ijelly (NERV fork)

Fork of [safiyu/ijelly](https://github.com/safiyu/ijelly), a Jellyfin CSS theme, with small changes for the owner's Jellyfin. Upstream's README is left untouched so syncs stay clean.

## Used by

NERV's `scripts/reconcile-jellyfin-branding.sh` imports the pinned tag through jsDelivr: `IJELLY_IMPORT` points at `sdvaletone/ijelly@3.1.2-nerv.2/ijelly.css`. See [NERV repos](https://github.com/sdvaletone/NERV/blob/main/docs/repos.md).

## What differs from upstream (3.1.2-nerv.2, on 3.1.2)

- Detail-page text stays clear of the poster on tablet and phone widths (also in `3.1.2-nerv.1`).
- Apple red accent (`#ff375f`) and a decluttered library on phone widths.

The same two commits sit on `main` ahead of upstream.

## Build / update

1. Commit the change on a branch from the upstream release tag.
2. Tag it `<upstream>-nerv.N` (for example `3.1.2-nerv.3`) and push the tag.
3. Bump `IJELLY_IMPORT` in NERV and rerun the branding script. Never import a moving branch.

## Related

[NERV](https://github.com/sdvaletone/NERV) · upstream [safiyu/ijelly](https://github.com/safiyu/ijelly)
