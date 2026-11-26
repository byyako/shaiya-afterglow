# Shaiya Toolkit

Shaiya Toolkit is a separate open-source project by byyako: a command-line tool (`shaiya`) and two desktop apps for your own copy of Shaiya game data. These pages are a copy of its documentation.

!!! info "Copy of the toolkit documentation"
    Version v0.5.0, copied from the [project's repository](https://github.com/byyako/shaiya-toolkit/tree/v0.5.0). The copy is replaced at each release; the repository is the source.

## In short

- **What it does:** browse, extract and edit a client's `data.sah` and `data.saf`, build, sign, apply and roll back `psNNNN.patch` files, convert SData files, identify client files, and edit, check and make server map files (`.svmap`) with their client copies.
- **Which clients:** see the [version matrix](toolkit/version-matrix.md).
- **Safety:** it works on your own copy of the game, ships no game files and downloads none. Changes to a client folder are journaled so they can usually be rolled back; the pages say what cannot.
- **Downloads:** on the [releases page](https://github.com/byyako/shaiya-toolkit/releases) of the project. This site hosts none.

## Where to start

- [Toolkit home](toolkit/home.md), then [Install](toolkit/install.md) and [Getting started](toolkit/getting-started.md).
- The tools: the [shaiya command line](toolkit/tools/shaiya.md), the [Shaiya Toolkit desktop app](toolkit/tools/toolkit.md) and the [Shaiya SVMap Editor](toolkit/tools/svmap-editor.md).
- [Modding files](toolkit/guides/mod-files.md), [making patches](toolkit/guides/make-a-patch.md), [SData files](toolkit/guides/sdata-files.md), [undo and recovery](toolkit/guides/undo-and-recovery.md).
- The file formats, as the tools read and write them: [archive](toolkit/formats/archive.md), [patch](toolkit/formats/patch.md), [SData wrapper](toolkit/formats/sdata-wrapper.md), the server map [`.svmap`](toolkit/formats/svmap.md) and the other map, model and table files listed under Formats.

Shaiya and its trademarks belong to their owners.
