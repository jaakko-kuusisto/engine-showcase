# Engineering verification

Reference engine revision: c670ad0

The following summarizes documented project verification.
The complete engine test suite was not independently
rerun while preparing this showcase.

## Architecture checks

- Rejection of circular and undeclared imports.
- Enforcement of module dependency layers.
- Detection of changed public declarations.
- Verification of compiler-classified export effects.
- Detection of unexpected executable symbols.
- Independent application build selection.

## Runtime evidence

The project documents:

- C and C++ interoperability checks.
- Bounded buffer capacity and retry tests.
- Automated X11 input and reference image comparisons.
- Synchronous resource acquisition failure tests.
- Independent simulation world lifetimes.
- Bytewise deterministic command replay comparisons.
- Replay comparisons across ten isolated processes.

## Limitations

The documented verification primarily targets
Linux x86-64 with a pinned compiler toolchain.

It does not establish universal platform compatibility,
asynchronous lifecycle safety or GPU correctness.

Native adapter internals require separate review.

Application screenshots demonstrate experimental
functionality, not production readiness.
