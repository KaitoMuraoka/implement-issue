---
name: implement-issue
description: Use when given a GitHub Issue (URL or number) or a plain-language request to implement. Creates a new branch from the current branch, implements the change, verifies it on the iOS Simulator or Android Emulator, has two subagents perform a code review and a design review, addresses findings and re-requests review, reports the result with the changes left uncommitted for the user to review, and commits in appropriately sized units only after the user's review is complete.
argument-hint: "[issue-url | issue-number | request]"
---
Create a new branch from the current branch and implement the given Issue (or the plain-language request).
Follow the steps below in order. Do not skip any step.

## 0. Preparation
- Run `git status`. If there are uncommitted changes, stop and ask the user how to handle them.
- For an Issue, read the body and comments with `gh issue view <number or URL> --comments` to understand the scope.
- Record the current branch as the base branch with `git branch --show-current`. Do not assume a specific branch name (such as develop or main). If HEAD is detached, ask the user.
- Create a new branch from the base branch with `git switch -c <new-branch-name>`.
  - Check the existing naming convention with `git branch -a` and follow it.
  - If there is no convention, use `feature/<issue-number>-<short-english-slug>` (or `feature/<short-english-slug>` for a plain-language request).

## 1. Implementation
- Make the minimal change that satisfies the Issue (or request).
- Follow the existing code style and design patterns.

## 2. Verification
When the implementation is done, confirm that the change works correctly in a device-equivalent environment.

- iOS (an `.xcodeproj` / `.xcworkspace` exists): build and launch on the Simulator.
- Android (`gradlew` exists): build and launch on the Emulator.
- Actually operate the changed screens or features and confirm they behave as expected. If the `device-interaction` skill is available, use it to take screenshots and perform UI interactions.
- If there are existing tests, run them and confirm nothing is broken.
- If verification is not possible (for example, the Simulator / Emulator cannot be launched, or the verification steps are unclear), do not skip it silently. Report the reason to the user and ask for instructions.

## 3. Agent review
Before committing, launch two subagents in parallel in a single message and request reviews.

- Give each subagent the materials, not your own conclusions.
  - A summary of the Issue (request)
  - The diff against the base branch (`git diff <base-branch>`, plus the list and contents of untracked files)
  - Paths of related files
- Code reviewer's focus: bugs, edge cases, error handling, readability, and consistency with existing conventions.
- Design reviewer's focus: separation of responsibilities, dependency direction, consistency with existing design patterns, and unnecessary abstractions or over-engineering.
- Ask each reviewer to classify findings as "must fix" or "optional", and to state "no issues" explicitly when there are none.

When you receive findings, proceed as follows.
1. Judge the validity of each finding based on the code. For findings that are not valid, summarize the reason and do not address them.
2. Address the valid findings. If a fix affects behavior, redo the verification in step 2.
3. Ask both subagents to review again (you may continue with the same agents via SendMessage).
4. Repeat until both reviewers report "no issues". If it does not converge after three rounds, summarize the remaining findings and consult the user.

## 4. Report
Once step 3 concludes with no issues, report the following to the user. Do not commit yet.
- The names of the base branch and the created branch
- A summary of the changes, with the list of changed files
- How the change was verified and the results
- Review findings that were addressed, and findings that were not addressed with the reasons
- The proposed commits: for each one, the message and the files it includes

## 5. Human review
Ask the user to review the changes, and stop until they reply.

- Leave every change uncommitted and unstaged in the working tree. The user reviews the diff in their IDE, and once changes are committed the IDE no longer shows clearly what was modified.
- If the user has findings, address them, redo the verification in step 2 if behavior is affected, and redo the agent review in step 3. Then report (step 4) and ask for review again, still without committing.
- If the user only wants the commit split or messages changed, revise the proposal and confirm it with them.
- The review is complete only when the user explicitly says so or gives permission to commit. Invoking this skill is not permission to commit.

## 6. Commit
Only after the human review in step 5 is complete, commit in appropriately sized units.

- Split commits by logical unit of change (e.g., refactoring vs. feature addition, main change vs. added tests).
- Specify files explicitly with `git add` so that unintended files are not included.
- Check the existing conventions (language, prefixes, how Issue numbers are written) with `git log` and follow them. Write the reason for the change (Why) in the commit body.
- When done, show the user the list of commits (`git log --oneline <base-branch>..HEAD`).

## Prohibited
- Do not run `git add` or `git commit` before the human review in step 5 is complete.
- Do not run `git push`, create pull requests, or merge. The user will instruct these separately if needed.
- Do not read or commit files containing secrets, such as `.env`.
