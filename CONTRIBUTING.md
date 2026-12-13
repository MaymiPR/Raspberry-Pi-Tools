# Contributing to Raspberry Pi Tools

Issues and pull requests are welcome.

## Adding or changing a tool

- Keep each tool self-contained in a single `Pi-<Name>.sh` file.
- Follow the style of the existing scripts: the banner and the numbered steps.
- Say in the tool's opening lines and in the README table whether it needs `sudo`, and what it deletes, if anything.
- When you add a tool, add it to the `TOOLS` list in [`Pi-Tools-Installer.sh`](Pi-Tools-Installer.sh) and to the
  table in the [README](README.md).

## Checking a change

ShellCheck runs on every push and pull request. Run it locally before you open one:

```bash
shellcheck --severity=warning *.sh
```

Then run the changed tool on a Raspberry Pi and say in the pull request which Pi model and OS version you used.

## Reporting a problem

Use the issue templates for bugs and ideas. Report a security problem privately instead: see
[SECURITY.md](SECURITY.md).

## Deviations from the standard

- One workflow, ShellCheck (`shellcheck.yml`), and no CI, release workflow or version tags: each tool is a single
  shell script with nothing to build, and the installer downloads the tools from `main`.
