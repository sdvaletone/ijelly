# ijelly (NERV fork)

Fork of [safiyu/ijelly](https://github.com/safiyu/ijelly), a Jellyfin CSS theme, with small changes for the owner's Jellyfin. Upstream's README is left untouched so syncs stay clean.

## Used by

NERV's `scripts/reconcile-jellyfin-branding.sh` imports the pinned tag through jsDelivr: `IJELLY_IMPORT` points at `sdvaletone/ijelly@3.1.2-nerv.3/ijelly.css`. See [NERV repos](https://github.com/sdvaletone/NERV/blob/main/docs/repos.md).

## What differs from upstream (3.1.2-nerv.3, on 3.1.2)

- Detail-page text stays clear of the poster on tablet and phone widths (since `3.1.2-nerv.1`).
- Decluttered library on phone widths (since `3.1.2-nerv.2`).
- Violet accent (`#8d7ab5`) to match the NERV Glass layer, replacing Apple red. Text on an accent fill uses dark ink (`--apple-on-accent`, 5.1:1) because white was 3.8:1. The Jellyfin 12 MUI palette channels now carry the accent instead of stock blue (`3.1.2-nerv.3`).
- TV detail pages without a backdrop no longer leave an empty half-screen band above the title (`3.1.2-nerv.3`).
- Phone cards no longer show a dark dot where the hidden overlay button was (`3.1.2-nerv.3`).
- Subtitle centring backported from upstream 3.1.3 (`3.1.2-nerv.3`).

These commits sit on `main` ahead of upstream.

## Build / update

1. Commit the change on a branch from the upstream release tag.
2. Tag it `<upstream>-nerv.N` (for example `3.1.2-nerv.3`) and push the tag.
3. Bump `IJELLY_IMPORT` in NERV and rerun the branding script. Never import a moving branch.

## Related

[NERV](https://github.com/sdvaletone/NERV) · upstream [safiyu/ijelly](https://github.com/safiyu/ijelly)
