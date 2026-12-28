# Hello Sensus

Apps for SPAppstore, the app installer for the head unit.

## Add this repository

In SPAppstore, open **Repositories**, press **Add repository** and type this
repository's GitHub name, `user/repo`, or the web address of this folder.

## Nemoplay for IHU 3.0

CarPlay in full view (748x856), decoded in hardware. Install it through the Store. For use while parked: it is a test build.

Every version is in `packages/`, and its buildable source with the licenses in `sources/`.

## For the maintainer

`repo-tool.py` is in the `tools` folder of SPAppstore; `docs/repositories.md` there explains it.

    python repo-tool.py add    . path/to/app-folder --version 1.0.0 --summary "What it does"
    python repo-tool.py check  .
    python repo-tool.py test   .        # installs every app with the real Store service, on a PC
    python repo-tool.py remove . "App name"

Commit `spappstore.json` and `packages/` and push: the Store reads the published files.
