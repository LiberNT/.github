# Security policy

## Reporting a vulnerability

Please do not report security vulnerabilities in public issues, pull requests or chat.

Report them privately through GitHub: open the **Security** tab of the affected repository and click **Report a vulnerability**.
For the operating system, use [this form](https://github.com/LiberNT/LiberNT/security/advisories/new).
Only the reporter and the people handling security for LiberNT can see the report.

Please include:

- the affected component
- the architecture (amd64, arm64, riscv64 or i386), and whether it is a debug or release build
- the commit or release you tested
- who can trigger the problem, and what they gain
- the steps to reproduce it, or the source lines if you found it by reading code

Reports found with automated or AI tools are welcome if you have checked them yourself. Say what you ran and what you did not.

LiberNT is a clean-room project. Do not send material taken from leaked or incompatibly licensed Windows source code.

## Which versions are covered

LiberNT is in active development, and its builds are pre-releases for testing. Security fixes go into the `master` branch and the
next published build. Older builds do not get separate fixes, so update to the newest build.

## What counts as a vulnerability

A bug is a vulnerability if it lets someone cross a security boundary. Examples:

- a remote machine, web page, file or attached device runs code, reads private data or crashes the system
- a program gains the rights of another user, the system or the kernel
- a sandboxed or low-integrity program escapes its restrictions
- a signature, certificate or access check can be bypassed
- a default setting exposes the system in a way that is not documented

These are normally handled as ordinary bugs, and can be reported in public:

- actions that already need administrator rights, unless they bypass a documented protection
- crashes that affect only the program and user that caused them
- a missing hardening feature, with no vulnerability that it would have stopped
- documented development or debugging options that someone chose to turn on

If you are not sure, report it privately.

## Third-party code

LiberNT includes code from other projects, such as ReactOS, Wine and several libraries. If a vulnerability also affects the
original project, we will tell that project and try to agree on a disclosure date. You can report to both.

Vulnerabilities in drivers and programs that LiberNT does not distribute belong with their own vendors. Tell us if LiberNT makes
the problem worse.

## What to expect

These are targets for a volunteer project, not guarantees:

| Step | Target |
|---|---|
| We confirm that we received the report | 7 days |
| We tell you whether we accept it, and how serious we think it is | 21 days |
| We publish a fix and an advisory | 90 days from the report |

We may agree on a different date with you, for example when a fix is difficult or another project is affected. If a vulnerability is
being exploited or is already public, we will publish what users need to know as soon as we can, even without a fix.

If you get no answer within 14 days, open a public issue that asks for a security contact. Do not include any details.

## Advisories and CVE IDs

We publish advisories on the **Security** tab of the affected repository; those for the operating system are
[listed here](https://github.com/LiberNT/LiberNT/security/advisories). Each one names the affected and fixed versions, the impact,
any workaround and the reporter, unless the reporter prefers not to be named.

We aim to request a CVE ID for each confirmed vulnerability in a published build, including those we find ourselves. Bugs that can be fixed
independently get separate IDs. One bug in shared code gets one ID, however many components use it. Bugs that never reached a published
build do not normally get an ID.

CVE IDs currently come from GitHub. If the original project of an affected component assigns its own CVE IDs, we ask that project first.

## Research in good faith

We will not pursue or support legal action over research that follows this policy, uses only systems and data you own or have
permission to test, and gives us a reasonable chance to fix the problem before it is made public. The project's websites and other
people's installations are not test targets.

LiberNT does not pay bug bounties.
