<img width="201" height="180" alt="Zenith Icon Color" src="https://github.com/user-attachments/assets/027295bb-7bc3-446a-9e22-6ef83ec5c114" />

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
  - **Tip:** Copy the changed fucntions' code into the AI Agent of your choice and ask it to give you Doxygen comments. Then paste it into the header file, check them for accuracy, and ensure they match the style of the existing Doxygen comments. 
- Ensure your code is functional before pushing, especially when pushing a large set of changes. At minimum, it must build and pass existing tests (if avaliable).
  - Exceptions may be made when:
    - The code is nearly complete but has a few minor issues outside your control (for example, an upstream dependency or unavailable hardware).
    - The work is being handed off to another team member for debugging or completion.
  - When an exception applies, push to a feature branch (not `main`) and state in the commit message or PR description what is incomplete and who is taking it over.

## Repository Life Cycle

This repository is not connected to an organization or group, so it is owned by one individual team member. If the current owner is unable to continue their duties, it is their responsibility to transfer ownership to another team member before their absence. For a smooth transition, complete the following steps:

- Inform the team of your pending absence and your estimated departure date.
- Select a willing successor to take over ownership.
- Ensure that all of your tasks and work are either completed or in a state that can be passed on to other team members. This includes:
  - Making sure your code changes are readable and clean:
    - Remove unused or commented-out code.
    - Ensure changes follow the established [Code Standards](#code-standards).
  - Pushing any uncommitted changes to the codebase.
  - Updating the:
    - Wiki documentation
    - Inline comments
    - Doxygen comments
  - Merging any feature branches into `main`.
- Contact your successor and make sure they are prepared for the ownership transfer, including:
  - Completing the setup process found in the [Startup Guide].
  - Gaining a basic understanding of Git and GitHub usage.
  - Although not necessary, providing some insight and tips may help the new owner.
- Create a new Discussions post in the _Announcements_ category announcing your departure from the project. It must include:
  - Your selected successor
  - The date on which you will relinquish responsibility for the codebase
  - Any final updates to the project, if necessary         

## Action Plans for Possible Events

For any event below, tell the team as soon as you notice it (use the team's usual chat channel) so that no one else builds on top of the problem.

### Broken `main` branch (build or tests fail)

1. Notify the team and ask everyone to pause pushing or merging to `main`.
2. Identify the commit that caused the failure.
3. Revert that commit (`git revert <commit>`) and push the revert, rather than rewriting history, so `main` is working again quickly.
4. Fix the problem on a feature branch and push or merge it to `main` only once it builds and passes tests.

### Owner is suddenly unavailable

(No advance notice, so the transfer steps above could not be followed.)

1. Team members try to contact the owner through all available channels.
2. If there is no response within a reasonable time (suggested: 7 days), the team meets to agree on a successor.
3. Team members with write access continue pushing their work to feature branches in the meantime.
4. Consider moving the repository to a GitHub organization, which avoids a single point of failure. Moving it is recommended even if the owner returns.

### Secrets or sensitive data committed by mistake

(API keys, passwords, tokens, and similar.)

1. Revoke or rotate the exposed credential immediately. Assume it is compromised, since removing it from the repository does not undo the exposure.
2. Remove the data from the codebase and push the fix.
3. Tell the owner. If the data remains in the Git history and matters, the owner decides whether to clean the history.

### Hardware or upstream dependency is unavailable

1. Notify the team and note the blocker in the relevant issue or commit message.
2. Continue work that does not depend on the blocker, or mock/stub the missing piece.
3. Follow the exception process in the Pre-Commit Check if you must push untested code: push to a feature branch and state what is incomplete.

### Accidental loss of work or a bad force-push

1. Stop pushing and tell the team.
2. Check teammates' local clones and `git reflog` for the lost commits.
3. Push the recovered work to a new branch and review it before pushing it to `main`.

[Startup Guide]:https://github.com/evanharbison02/Group-3-Small-Satellite-Repository-/wiki/Start%E2%80%90up-Guide