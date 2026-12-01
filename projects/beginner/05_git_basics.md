---
title: Git Basics
description: Master version control fundamentals through practical Git operations
tags: [build, git, version-control]
---

## Learning Objectives

- Understand Git's distributed version control model
- Learn core Git commands and workflows
- Implement proper branching strategies
- Connect local repositories to remote platforms (GitHub)
- Document code changes with meaningful commit messages

## Prerequisites

- Task 02 (terminal basics)
- A GitHub account (or any Git hosting service)

## Requirements

You are required to create a local Git repository, connect it to GitHub, and perform the following operations:

1. **Repository Creation and Setup**
   - Initialize a repository (`git init`)
   - Configure your identity (`git config --global user.name` / `user.email`)
   - Create a `README.md` with a project description
   - Add a `.gitignore` for common files (`node_modules/`, `.env`, `*.log`)

2. **Working with Changes**
   - Create and edit files in your repository
   - Check file status (`git status`)
   - Stage changes (`git add`)
   - Commit with meaningful messages following Conventional Commits (`git commit -m "feat: ..."`)

3. **Remote Repository Integration**
   - Create a GitHub repository
   - Connect local to remote (`git remote add origin <URL>`)
   - Push local commits to GitHub (`git push -u origin main`)
   - Clone the repository to a different location (`git clone <URL>`)

4. **Branching and Merging**
   - Create a feature branch (`git checkout -b feature-x`)
   - Make changes on the feature branch
   - Merge back to main (`git merge feature-x`)
   - Resolve merge conflicts

5. **History and Collaboration**
   - View commit history (`git log --oneline --graph`)
   - Compare differences (`git diff`)
   - Pull changes from remote (`git pull`)

6. **Pull Request Workflow**
   - Open a pull request for a feature branch on GitHub
   - Review your own pull request: read the diff line by line and leave at least two review comments
   - Merge the pull request

## Automate and Verify

- **What can be automated?** Checks before a commit: formatting, linting, and secret detection through a pre-commit hook.
- **How do you verify the result?** Read `git diff --staged` before every commit and review every pull request line by line. Reading a diff is the skill that underlies every later task: a change from a colleague, a script, or an AI agent all arrive as a diff you must be able to judge.
- **What must stay under human control?** The merge. Never merge a change you cannot explain, and never push secrets: check for `.env` files and tokens before every push.

## Stretch Goals

- Protect the main branch so that changes require a pull request
- Install a pre-commit hook that blocks commits containing secrets
- Use `git rebase` to maintain a clean project history
- Configure SSH key authentication for GitHub

## Deliverables

- A GitHub repository with:
  - At least 5 commits showing progression of work
  - A feature branch that was merged back into main
  - A meaningful `README.md`
  - A properly configured `.gitignore`
  - A merged pull request with your review comments
- Documentation of the commands used and lessons learned
- A short written answer to the Automate and Verify questions

## References

- [Git Official Documentation](https://git-scm.com/doc)
- [Pro Git Book (free)](https://git-scm.com/book/en/v2)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Interactive Git Branching](https://learngitbranching.js.org/)
- [GitHub Guides: Hello World](https://guides.github.com/activities/hello-world/)
- [Git Cheat Sheet - GitHub](https://education.github.com/git-cheat-sheet-education.pdf)

---

Once you complete this task you will have a solid understanding of Git workflows, branching, and remote collaboration - essential skills for anyone who practices DevOps, and a prerequisite for every task that follows.
