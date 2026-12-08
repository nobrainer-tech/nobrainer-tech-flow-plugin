# Release check

In this edition Flow never downloads, installs or replaces its own files. The client's plugin
manager installed it and owns every update.

When the user asks whether Flow is current, read the installed plugin version and compare it with
the latest release on the canonical repository's releases page. Name both versions and link the
release notes. An unavailable or failed check is `UNVERIFIED` or `CHECK_FAILED`, never `CURRENT`.
To update, the user updates the plugin in the client's plugin manager; the agent runs no installer,
fetches no release and changes no installed file.
