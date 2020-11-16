## Iteration 3 Plan
**Goal**: Improve the web application to displays a story card on the homepage, add user authentication with OAuth, and registration can be used.

## Features
1. Users can login with Google OAuth.
2. Users can login with Facebook OAuth.

## Acceptance Criteria
1. OAuth registration by using Google and Facebook can be used.
2. Displays story card with story title and author name.
3. All navigation links work correctly.
4. Text including CSS styling is easy to read on the screen.

## Retrospective and TA suggestions
**2 November 2020**
- ***What went well?***
  - Homepage can displays a story card(sample story).
![](https://user-images.githubusercontent.com/47844417/98499559-7211f280-227c-11eb-94cf-e390b84847bc.png)
![](https://user-images.githubusercontent.com/47844417/98500260-97076500-227e-11eb-8cc2-333f10bce27c.jpg)
  - Done basic registration.
![](https://user-images.githubusercontent.com/47844417/98499733-f4021b80-227c-11eb-9044-391ec7841a13.png)
- ***What didn't go well?***
  - Misunderstanding about working time. On iteration3 task board specifies an iteration length of 2 weeks, so there is a large discrepancy in iteration3 and iteration4. Especially on feature OAuth.
![](https://user-images.githubusercontent.com/47844417/98489801-1b97ba80-2262-11eb-9a85-09a2721b49eb.png)
- ***What could have been improved?***
  - Web application with user authentication with OAuth.

**TA's**
- Bad commit messages:
* ""change branch name"" (Oct 26) — The branch name isn't ever changed by a commit.
*   ""push branch"" (Oct 27) — No detail.
*   ""demo static sites"" (Nov 1)
*   ""mapping url with index and detail"" (Nov 1) — Traditionally we use imperative form for commit messages
*     ⤷ ""Map urls for index and detail page""
*   ""fix conflict"" (Nov 1) — A merge commit should tell what it merges or reference a PR
*     ⤷ Merge branch 'url-mapping' into 'master'
*   ""stylesheet adjustment"" (Nov 2) — What adjustments? Why?
*     ⤷ ""Move CSS from internal to external"""

**Suggesstion**

• I don't think you should use tasks as GitHub Issues. Issues are issues, tasks are tasks. I believe they made connecting issues to GitHub Project possible to create a task board for fixing issues and bugs (which also integrates to connecting issues to PRs). I am no authority on this, however.