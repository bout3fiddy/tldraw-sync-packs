# tldraw-sync packs

The list of packs for [tldraw-sync](https://github.com/bout3fiddy/tldraw-sync).

A pack teaches a board's agents a craft. It is a folder with one page, `PACK.md`, that every
agent of a board given the pack is told when it starts, and beside it the scripts and examples
that page names. A board is given packs from its menu, under Packs.

| Pack | What it teaches |
| --- | --- |
| [design](https://github.com/bout3fiddy/tldraw-sync-pack-design) | Interface designs true to the app, at iPad and phone sizes, checked before shown |

## What this list holds

`packs.json` says, for each pack, its name, one line about it, and the repository it lives in.
It holds no version. A pack's releases are the tags `v<version>` of its own repository, and the
latest tag is the latest release, so releasing a pack never touches this list.

## A pack's repository

    pack.json     { "name", "about", "version" }, the version the same as the tag
    PACK.md       the page agents are told, at most 8000 characters
    scripts/      programs the page tells agents to run
    …             whatever else the page names

To add a pack, add its three lines to `packs.json`.
