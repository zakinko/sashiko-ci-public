# NetBSD src Review Prompts

Prompts for reviewing changes to the NetBSD src tree (kernel and userland).
Sashiko v.0.9.11 has no NetBSD project and its project list is compiled in,
so these are given to the released binary from outside:

    sashiko review BASE..TIP --project gnome --prompts projects/netbsd/prompts

The gnome profile is only the carrier. Of the compiled-in profiles it has the
least text of its own, does no Fixes: check, and expects no commit trailers.

## Layout

- `review-core.md`: what to look for, and what the gnome profile's own words
  mean here.
- `severity.md`: the four severity levels.
- `false-positive-guide.md`: what is normal in NetBSD, and what must not be
  dismissed.
- `report-template.md`: format of the report.
- `maintainers/`: notes loaded by the paths and identifiers a patch touches.

The source of each rule is named beside it, as a manual page or a path in the
src tree. They were read at NetBSD src trunk of 2026-12-28 (40f58ebacd10).
