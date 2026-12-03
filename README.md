# zbin-packs

Built resource packs for zBin's DiamondFire games, published automatically from their private repos.

Each game has a folder:
- `<game>/packs/<sha1>.zip` is one version of the pack, named by the SHA-1 of its contents. A version's URL never changes, so caches never serve a stale pack.
- `<game>/latest.txt` is one line: the download URL of the newest version.

Don't edit this repo by hand: the next publish builds on whatever is here.
