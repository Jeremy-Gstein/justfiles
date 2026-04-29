# justfiles used for various projects


```manpage
DESCRIPTION
    A collection of convenience commands for managing a World of Warcraft addon
    across multiple client installations (retail, beta, classic), as well as
    handling development, deployment, and release workflows.

EXAMPLE USAGE

    Set addon name dynamically:
        just --set addon_name MyAddon sync retail

    Sync addon to different clients:
        just sync retail
        just sync beta
        just sync classic
        just sync-all

    Remove addon from WoW directories:
        just rm retail
        just rm beta

    Inspect deployed files:
        just ls retail
        just ls beta

    Open addon folder in editor:
        just cd retail

    Release a new version (triggers packager CI):
        just build 1.2.0 "Add combat log batching"

    Commit a single file:
        just commit Core.lua "Fix event handling bug"

    Update local repository:
        just update

    Verify file integrity across environments:
        just checksum

    Debug configuration and paths:
        just debug

COMMANDS
    sync <client>
        Sync addon files to the specified client (retail, beta, classic).

    sync-all
        Sync addon to all supported clients.

    rm <client>
        Remove addon from the specified client directory.

    ls <client>
        List deployed addon files for the specified client.

    cd <client>
        Open the addon directory for the specified client in the editor.

    build <version> <message>
        Build and release a new addon version; triggers CI packaging.

    commit <file> <message>
        Commit a single file with a message.

    update
        Pull and update the local repository.

    checksum
        Verify file integrity across all environments.

    debug
        Output configuration details and resolved paths for troubleshooting.

OPTIONS
    --set addon_name NAME
        Override the addon name dynamically for the current command.

SUPPORTED CLIENTS
    retail
    beta
    classic
```
