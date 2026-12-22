# implement-issue

An [Agent Skill](https://agentskills.io) that takes a GitHub Issue (URL or number) or a plain-language request and carries it through to reviewed commits, made only after your own review:

1. Create a new branch from the branch you are currently on
2. Implement the Issue or request
3. Verify the change on the iOS Simulator or Android Emulator
4. Before committing, run two subagents in parallel: a code reviewer and a design reviewer. Address valid findings and ask both to review again until they report no issues
5. Report the result and the proposed commits
6. Wait for your review. Changes stay uncommitted so you can see the diff in your IDE
7. Once your review is complete, commit in logical units, following the repository's commit message conventions

The skill never pushes, opens pull requests, or merges. Those are left to you.

## Installation

```sh
npx skills add KaitoMuraoka/implement-issue
```

## Usage

Pass an Issue or describe the task to your agent, for example:

```
Implement https://github.com/owner/repo/issues/123
```

## Requirements

- An agent that supports Agent Skills and subagents (e.g. Claude Code)
- `git` and the [GitHub CLI](https://cli.github.com/) (`gh`), authenticated, when working from Issues
- Xcode with an iOS Simulator, or the Android SDK with an emulator, for verification

## License

[MIT](LICENSE)
