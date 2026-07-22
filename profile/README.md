# GitHub Organization Profile

The `dawnportinfo-design` organization profile is published and should be used as the reviewer-friendly landing page for the application organization URL.

- Organization URL: https://github.com/dawnportinfo-design/
- Profile repository: https://github.com/dawnportinfo-design/.github
- Published profile README: https://github.com/dawnportinfo-design/.github/blob/main/profile/README.md

The public `profile/README.md` content should stay aligned with the profile text below whenever repository descriptions or review order changes.

## Dawnport Crisis Access Toolkit

Dawnport is a prototype-stage, safety-bounded open-source toolkit for at-risk civil society operators, independent media teams, diaspora communities, and digital safety supporters.

The toolkit connects six small tools into one crisis-access workflow:

1. reduce risky phone-number dependency
2. publish signed mirror metadata
3. check mirror readiness before public announcements
4. review screenshots, PDFs, and support artifacts for visible identity leaks
5. study localized phishing patterns with synthetic examples
6. preserve first-hour evidence and public-update discipline during DDoS pressure

## Repositories

| Repository | Purpose |
|---|---|
| [number-exit-kit](https://github.com/dawnportinfo-design/number-exit-kit) | Local-first toolkit for reducing risky phone-number dependency in account recovery and support workflows. |
| [signed-mirror-manifest](https://github.com/dawnportinfo-design/signed-mirror-manifest) | Signed manifest specification and CLI for publishing and verifying trusted mirror URL metadata. |
| [mirror-readiness-checker](https://github.com/dawnportinfo-design/mirror-readiness-checker) | Go CLI for checking mirror readiness, signed manifest compatibility, and publication safety boundaries. |
| [visual-leak-checker](https://github.com/dawnportinfo-design/visual-leak-checker) | Synthetic-first visible identity leak review for screenshots, PDFs, and shared support artifacts. |
| [phishing-locale-corpus](https://github.com/dawnportinfo-design/phishing-locale-corpus) | Synthetic corpus schema and validator for safer locale-specific phishing style research. |
| [ddos-first-hour](https://github.com/dawnportinfo-design/ddos-first-hour) | First-hour DDoS response planner for evidence discipline, DNS state, mirror sources, and public updates. |

## Review First

Start with:

- [number-exit-kit](https://github.com/dawnportinfo-design/number-exit-kit)
- [signed-mirror-manifest](https://github.com/dawnportinfo-design/signed-mirror-manifest)
- [mirror-readiness-checker](https://github.com/dawnportinfo-design/mirror-readiness-checker)

Then inspect the companion tools for artifact review, synthetic phishing research, and first-hour incident planning.

## Safety Boundary

The repositories use synthetic examples and reviewer-ready checks. They should not be described as live operational validation, certain account recovery support, certain censorship access, complete identity protection, network attack protection, or live threat intelligence.

## Suggested Topics

`digital-security`, `human-rights`, `internet-freedom`, `civil-society`, `open-source`, `synthetic-data`, `local-first`
