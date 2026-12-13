# CLAUDE.md: instructions for working in Raspberry-Pi-Tools

Shell scripts for a Raspberry Pi, each a single `Pi-<Name>.sh`, installed by `Pi-Tools-Installer.sh` from `main`.
Read this page first, then [CONTRIBUTING.md](CONTRIBUTING.md).

## The check

```text
shellcheck --severity=warning -- *.sh
```

CI runs the same (`shellcheck.yml`). Run it before every push; a change to a tool also runs on a Pi, and the pull
request names the Pi model and OS version.

## Rules for a change

- One tool, one self-contained `Pi-<Name>.sh`, in the style of the others: the banner and the numbered steps.
- The tool's opening lines and the README table say whether it needs `sudo` and what it deletes, if anything.
- A new tool is added to `TOOLS` in `Pi-Tools-Installer.sh` and to the README table.
- `main` is what users install, so it must always work: branch, pull request, squash-merge.

## Never

- Never rename or remove a tool, or `Pi-Tools-Installer.sh`, without the owner's yes: install links point at them.
- Never add a version tag, CI or release workflow: the repository records their absence as a deviation.
