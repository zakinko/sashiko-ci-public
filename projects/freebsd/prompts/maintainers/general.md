+++
title = "General"
paths = ["*"]
+++
# General: maintainer notes

- The style guide is style(9), with style.Makefile(5), style.mdoc(5) and
  style.lua(9) beside it. It is not applied to old code for its own sake. Of
  its points, one touches correctness: numerical arguments of a program are
  checked for accuracy.
- A change of behaviour, of an option or of an interface changes its manual
  page too. In mdoc each sentence starts on a new line.
- A file that the build no longer installs gets a dated entry in
  ObsoleteFiles.inc, or in tools/build/mk/OptionalObsoleteFiles.inc if it
  depends on a src.conf(5) option. There are no set lists.
- One change per commit. An unrelated clean-up in a bug fix is worth a remark
  of Low severity at most.
