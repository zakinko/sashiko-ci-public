# Severity

Reason from who is affected and what is lost.

## Critical

- Memory corruption or a wrong result in library code on a common system from
  input that a caller may take from outside.

## High

- A crash, deadlock or wrong result in library code in normal use.
- A build failure on a system or compiler that built before.
- A public header changed so that correct user code no longer compiles.

## Medium

- A failure limited to one less common system, option or release that the change
  says it supports.
- A test that hides a failure it used to show.
- A commit in the middle of a series that does not build.

## Low

- A leak or missing check in test code that ends at once.
- A message that claims more than the diff does.

Style alone is not a finding. A preference for another interface is not a
finding when the one used is correct.
