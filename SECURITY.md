# Security policy

## Report a problem

Do not open a public issue for a security problem.

Report it privately on GitHub: [PloppHQ/plopp → Security → Report a vulnerability](https://github.com/PloppHQ/plopp/security/advisories/new) (GitHub's private vulnerability reporting). Only the maintainers see the report.

Please include:

- the Plopp version (Plopp → About Plopp) and the macOS version,
- what an attacker can do, and what they need first (for example: on the same tailnet without the token, a host with a token, an app in the library),
- the steps or a small test that shows it.

We answer within 7 days. We tell you when a fix is released, and we name you in the release notes if you want.

## What is in scope

The security model in the [README](README.md#security-model) says what Plopp protects and what it does not. Reports about the protected parts are in scope, for example:

- an app that reads the data, pages or token of another app, or calls Plopp's internal commands,
- a request to the sharing server that works without the right token,
- a host that gets code into Plopp's own interface, or files outside the picture cache, on the Mac that uses its apps,
- a path that reads or writes outside an app's file area or a granted folder,
- the access token in a file, a log or a URL.

Out of scope for v1 (see the README): other programs and other users on the same Mac, networks other than Tailscale, and what an app's own code does with its data.

The source of the code that keeps apps apart (the server of an app, the file access, the SDK) is public, so that you can read and check it: [PloppHQ/cli → kit](https://github.com/PloppHQ/cli/tree/main/kit). Problems in the command line tool or the skill: report them here too.

## Supported versions

Only the newest release gets security fixes. Plopp updates itself; the command line tool updates with `brew upgrade` or the install script.
