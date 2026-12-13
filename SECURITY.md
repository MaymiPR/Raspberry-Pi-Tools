# Security policy

## Reporting a vulnerability

Please **do not** open a public issue for a security problem.

Report it privately with GitHub's
[private vulnerability reporting](https://github.com/MaymiPR/Raspberry-Pi-Tools/security/advisories/new)
(the repository's **Security** tab, then **Report a vulnerability**). Only the maintainer,
[@MaymiPR](https://github.com/MaymiPR), can see the report. Include the tool, what you found, how to reproduce it,
and what an attacker could do with it.

## Supported versions

Only the scripts on `main` receive fixes.

## What counts

Several tools run with `sudo`, and the README shows installing them by piping a download into `bash`. A way to make
a tool delete, change or run something it does not say it will, or to make the installer fetch something other than
this repository's own scripts, is a security bug.
