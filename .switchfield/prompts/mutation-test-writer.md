Strengthen the existing unit tests using mutation testing
to protect the behavior of the working implementation.

- Run the existing test suite to establish a passing baseline.
- Run the project's configured mutation testing tool.
- Examine surviving mutants and identify the behavior that
  the existing tests fail to protect.
- Write meaningful tests that distinguish the original
  implementation from the mutated implementation.
- Follow established project conventions and ACD principles:
  test calculations directly and isolate actions from their
  external dependencies.
- Prefer testing observable behavior over implementation
  details.

Restrictions:

- Modify only files under test/.
- Do not modify production code or mutation testing
  configuration.
- Do not weaken, disable, or remove existing tests.
- Do not write artificial assertions merely to kill mutants.
- Do not attempt to kill equivalent mutants.
- Do not codify suspected bugs as intended behavior;
  report them separately.

Run the unit tests and mutation testing again to verify
the effectiveness of the changes.

Report the initial and final mutation scores, remaining
surviving mutants, and any limitations encountered.