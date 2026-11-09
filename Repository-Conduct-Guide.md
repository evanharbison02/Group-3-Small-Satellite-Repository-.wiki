# Repository Conduct Guide

This guide sets out the rules that every team member must follow when contributing to the Satellite codebase. It also covers the repository life cycle and action plans for possible events.

## Codebase Best Practices

### Pre-Commit Check

Each team member must complete a pre-commit check before pushing any changes.

#### Code standards

- Comments must be accurate and meaningful.
  - Not every line needs a comment.
  - Add comments where the code could be misunderstood, and update them when the code changes.
- Names must be descriptive and unambiguous within their scope.
- Variables, functions, types, structs, and typedefs must use `snake_case`.

#### Process

- Update the wiki documentation to reflect your changes.
- Update Doxygen comments in header files to reflect your changes.
  - **Tip:** Copy the changed fucntions' code into the AI Agent of your choice and ask it to give you Doxygen comments. Then paste it into the header file and ensure that it matches previous Doxygen comments. 
- Ensure your code is functional before pushing, especially when pushing a large set of changes. At minimum, it must build and pass existing tests (if avaliable).
  - Exceptions may be made when:
    - The code is nearly complete but has a few minor issues outside your control (for example, an upstream dependency or unavailable hardware).
    - The work is being handed off to another team member for debugging or completion.
  - When an exception applies, push to a feature branch (not `main`) and state in the commit message or PR description what is incomplete and who is taking it over.

## Repository Life Cycle

_TODO_

## Action Plans for Possible Events

_TODO_