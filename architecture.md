# Architecture

## Application-specific composition

Applications select the modules they require at build time.
A desktop editor does not need a simulation runtime,
and a headless simulation does not need graphical libraries.

## Dependency enforcement

Each module declares its sources, imports, foreign
functions, native adapters, libraries and consumers.

Automated checks compare these declarations against
the compiler's syntax tree and executable symbols.

Undeclared imports, prohibited dependencies and
unexpected global symbols are rejected.

## State ownership

The architecture separates application state,
simulation state and presentation resources.

Simulation modules operate independently of graphical
drivers. Explicit ownership and bounded observations
are used to limit coupling between components.

## Native interoperability

Dwarf C provides application orchestration and domain
logic. Native functionality is accessed through
explicitly declared C interfaces.

Foreign pointer validity and native implementation
correctness remain responsibilities of the caller
and adapter implementation.

## Design philosophy

Architectural constraints should be executable
engineering rules rather than documentation alone.

Prefer explicit composition, measurable behavior
and narrowly scoped interfaces over implicit
service discovery and unnecessary dependencies.
