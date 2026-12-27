# Hello Sensus

Apps for SPAppstore, the app installer for the head unit.

## Add this repository

In SPAppstore, open **Repositories**, press **Add repository** and type this
repository's GitHub name, `user/repo`, or the web address of this folder.

## Sensus CarPlay 0.1.0 for IHU 3.0

[App package](packages/0x000000C8-0.1.0.zip) · [Buildable source and licenses](sources/SensusCarPlay-0.1.0.zip)

Experimental wired video and touch for parked use only. No audio or microphone.
The live phone connection and display are unverified. Install through Homebrew.

## Nemoview 0.1.4 for IHU 3.0

[App package](packages/0x000000CA-0.1.4.zip) · [Buildable source and licenses](sources/Nemoview-0.1.4.zip)

Fullscreen CarPlay dashboard with DirectShow fallback, browser and touch. Supports both captured DiPO profiles and RemoteLogger applog output; car validation is pending. Install through Homebrew.

## For the maintainer

`repo-tool.py` is in the `tools` folder of SPAppstore; `docs/repositories.md` there explains it.

    python repo-tool.py add    . path/to/app-folder --version 1.0.0 --summary "What it does"
    python repo-tool.py check  .
    python repo-tool.py test   .        # installs every app with the real Store service, on a PC
    python repo-tool.py remove . "App name"

Commit `spappstore.json` and `packages/` and push: the Store reads the published files.
