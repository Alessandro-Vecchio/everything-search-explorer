# Documentation index

User-facing entry point: [README.md](../README.md).

These notes describe the prototype kept in this repository (a test lab whose
scripts still build and install it). The finished successor is
[Everything in File Explorer](https://windhawk.net/mods/everything-in-explorer)
by gilnett in the Windhawk mods catalog; report problems with that mod
upstream, not here.

## Reading order

1. [DESIGN.md](DESIGN.md) - partly historical. Original architecture, request
   protocol, PIDL format, IPC paging and shell-contract lessons. Prefer
   [README.md](../README.md) and the source code for current behaviour.
2. [DIRECT-XAML-REPLACEMENT.md](DIRECT-XAML-REPLACEMENT.md) - current for this
   prototype. How the XAML replacement of the native search box works.
3. [KNOWN-ISSUES.md](KNOWN-ISSUES.md) - current. Structured bug ledger with
   evidence, hypotheses and next steps. Produce evidence with
   `tools/diagnose.ps1`.
4. [DEBUGGING.md](DEBUGGING.md) - current. Crash-test methodology and lessons
   learned from a real Explorer crash-loop investigation.
