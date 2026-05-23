# Iruburu Launcher Releases

This repository stores public release artifacts for **Iruburu Launcher**.

The source code is maintained separately. This repository is only used for distributing installer files and enabling automatic updates.

## Downloads

Go to the [Releases](../../releases) page to download the latest launcher build.

## Auto Updates

Installed versions of Iruburu Launcher check this repository for new releases.

When a new compatible release is published, the launcher can download the update automatically and prompt the user to restart.

## Release Assets

Windows releases usually include:

- `Iruburu Launcher Setup.exe`
- `.nupkg` package files
- `RELEASES`

These files are generated automatically by the build workflow from the main launcher repository.

## Notes

Do not edit release assets manually unless you are replacing a broken release.

For automatic updates, stable release tags should use semantic versioning when possible, for example:

```txt
v0.1.0
v0.1.1
v0.2.0
