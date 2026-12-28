# Abseil Review Prompts

Prompts for reviewing changes to abseil-cpp. Sashiko v.0.9.11 has no Abseil
project and its project list is compiled in, so these are given to the released
binary from outside:

    sashiko review BASE..TIP --project gnome --prompts projects/abseil/prompts

The gnome profile is only the carrier, as for projects/netbsd.

The rules were read at abseil-cpp master of 2026-12-25 (c8713eceb8a9), from
CONTRIBUTING.md and the files named beside them.
