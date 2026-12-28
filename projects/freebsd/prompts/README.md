# FreeBSD src Review Prompts

Prompts for reviewing changes to the FreeBSD src tree (kernel and userland).
Sashiko v.0.9.11 has no FreeBSD project and its project list is compiled in,
so these are given to the released binary from outside:

    sashiko review BASE..TIP --project gnome --prompts projects/freebsd/prompts

The gnome profile is only the carrier, as for projects/netbsd.

## Layout

- `review-core.md`: what to look for, and what the gnome profile's own words
  mean here.
- `severity.md`: the four severity levels.
- `false-positive-guide.md`: what is normal in FreeBSD, and what must not be
  dismissed.
- `report-template.md`: format of the report.
- `maintainers/`: notes loaded by the paths and identifiers a patch touches.

The source of each rule is named beside it, as a manual page or a path in the
src tree. They were read at FreeBSD src main of 2026-12-28 (a0cb04755bae); the
rules for commit messages are from the Committer's Guide in the doc tree.
