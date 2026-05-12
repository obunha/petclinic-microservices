# GPM-198: GitHub Collaboration Process

## Branch Strategy
main: production branch, protected
dev: integration branch, protected
feature/GPM-{number}-{name}-{description}: all work happens here

## Workflow
1. Create feature branch from main
2. Do work, commit with GPM-number in message
3. Push to personal fork
4. Wait for CI to pass
5. Raise PR from fork to Achievers11-DevOps:dev
6. Add reviewers and assignee
7. Wait for 1 approving review
8. Maintainer merges to dev
9. dev PR to main via Osenat/Greg

## Commit Message Format
GPM-{number}: description of what was done

## PR Requirements
CI must be green
At least 1 reviewer approval
No conflicts with existing code
Author cannot merge own PR

## GitHub-Jira Integration
Connected via GitHub for Atlassian app
Branches with GPM-number auto-link to Jira tickets
Commits with GPM-number auto-appear on Jira tickets
PRs with GPM-number auto-link and trigger status transitions
