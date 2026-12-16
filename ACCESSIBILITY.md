# Accessibility

## Scope and goals

These shared defaults describe how accessibility is addressed across this
account's projects. Each repository's own accessibility page takes precedence.
The goal is to make its supported interfaces, documentation and contribution
process usable by people with disabilities. For web interfaces and rendered web
documentation, aim for [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).

This is a development target, not an account-wide conformance claim. A project
must identify its assessed versions, surfaces, methods and remaining barriers
before making a conformance statement.

## Supported surfaces

Projects may provide web or native applications, command-line tools, notebooks,
documentation or exported documents. Follow the affected project's README and
local accessibility guidance for supported environments. This shared page does
not establish a browser, operating-system or assistive-technology support
matrix for every repository.

Keep text available for diagrams and essential visual information. Command-line
output should explain results without relying on colour. Web and native
interfaces need appropriate keyboard, focus, labelling and assistive-technology
support; exported documents need checks appropriate to their format.

## Known limitations and assessment status

There is no complete account-wide accessibility assessment. A community-file
check establishes that guidance is present, not that a product meets WCAG or
works with a particular assistive technology. Automated testing covers only
some barriers. Unsupported or untested surfaces remain explicit limitations.

Projects should record known barriers, workarounds, tested versions and open
assessment work in their local accessibility page and issue tracker. Do not
interpret the absence of reported issues as proof that there are no barriers.

## Reporting a barrier

Report a non-sensitive barrier in the **affected repository**, using its bug or
documentation issue form, or a blank issue if needed. Include the page, command
or screen, version or commit, task attempted, expected behaviour and observed
difficulty. Environment details, assistive technology and a safe reproduction
can help; a disability diagnosis is not required.

Keep credentials and personal records out of public reports. Where private
information is necessary, use a verified private contact published by the
project, or request a private contact without disclosing those details.
Suspected vulnerabilities follow the affected project's security policy.
If GitHub itself blocks reporting, use the project's verified support contact
or ask a trusted person to submit the report for you.

For a problem in these shared instructions, open an
[issue here](https://github.com/edithatogo/.github/issues). For a central policy
or audit-tool problem, use
[repository-standards](https://github.com/edithatogo/repository-standards/issues).
The [support guide](https://github.com/edithatogo/.github/blob/main/SUPPORT.md)
describes the existing help routes.

## Contribution and verification

Prefer clear headings, descriptive links, meaningful alternatives for images
and errors that explain the next action. For changed interfaces, include the
actual automated and human checks in the pull request, together with affected
versions, results, untested surfaces and known limits. Use keyboard-only and
relevant assistive-technology evaluation for applicable user journeys. Use
format-specific evaluation for native applications and documents.

Follow each project's existing tests and contribution process. Do not replace
human evaluation of accessibility criteria with a successful automated scan or
claim product conformance from a passing community-file check.

## Ownership and maintenance

The affected repository's maintainer owns its accessibility guidance and
triages reports. Review local guidance when interfaces, support environments,
reporting routes or assessment evidence change. The account maintainer owns
these shared defaults. Work is prioritised according to impact and available
capacity; no response or remediation deadline is promised.
