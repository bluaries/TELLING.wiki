## Iteration 2 Plan
**Goal**: A working web application that displays the homepage and the login page.

## Features
1. A visitor can view a sample story card and search button in the homepage.
2. A visitor can view the login interface in the login page.

## Acceptance Criteria
The homepage and login page have been created.

## Retrospective and TA suggestions
**25 October 2020**
- ***What went well?***
  - The homepage and login page almost finished.
- ***What didn't go well?***
  - The login page is still not worked when we run a server, because we're trying to add regular registration ahead of time (iteration 4).
  - Story card on homepage that has not added yet.
- ***What could have been improved?***
  - The login page with regular registration.
  - Homepage can displays a story card.

**31 October 2020** (TA's)

- Why are you merging between feature branches(?) and re-merging some branches into master? In Feature Branching, once a branch has been merged, it's done. If there's any bugs, you branch a new branch out of the mainline (master) to fix it. The commit history looks confusing if you re-merge.
- If you are merging between feature branches because you want different people to work on different branches, that's fine, but do name the branches first by feature and then by name. (But then it complicates the merging process.)
- If it's because the feature is too complex and you need to split it into different PRs, that's very contrived. Maybe considering smaller PRs next time. But for the current situation, if you really want to do that, you should branch from the base feature branch, not from the mainline or somewhere else, so that when you merge it back to the feature branch, the history is not that messy.
- If it is because you want a feature of another branch that is not merged into the mainline yet, consider separating that part of the feature you want into a PR of its own. Cherry-pick the unfinished part of the feature into another branch and merge the finished feature you want to use into the mainline, then branch from the mainline.