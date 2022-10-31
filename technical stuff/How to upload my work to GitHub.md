## 1. Finish some work

Example: add the title to the home page.

## 2. Create a branch based on main

How do I know I am on main? `git branch`. If `main` is highlighted, you are in main branch.

### 2.1 Create a branch

To create a branch, you need to run the following command.

> Replace `branch-name` with [the name standardized](https://mind-origin.atlassian.net/wiki/spaces/TC/pages/884753/How+to+upload+my+work+to+GitHub# "#") in order to link the branch to the story in Jira.

`1git checkout -b branch-name`

## 3. Add your changes to the branch

> Replace `commit description` with the description of what you changed. More information on how to create a good description [here](https://www.youtube.com/watch?v=QGKTdL7GG24 "https://www.youtube.com/watch?v=QGKTdL7GG24").

`1git add . 2git commit -m "commit description"`

## 4. Upload your changes

### 4.1 First time

`1git push -u origin branch-name`

### 4.2 Second and next times

`1git push`

---

## References

-   [Spreadsheet Git commands](Spreadsheet%20Git%20commands.md)