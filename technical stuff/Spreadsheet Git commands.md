> [!warning]
> These commands **are not** to execute them sequentially.
> 

### Configure your user

Before you take the snapshot, you must configure the email and name used by git.

```bash
git config --global user.name "<firstname> <lastname>"
```

You must replace <firstname> and <lastname> to the respective information. Example:

```bash
git config --global user.name "Juan Lopez"
```

Then add the email.

```bash
git config --global user.email "<email>"
```

Replace <email> with your email. Example:

```bash
git config --global user.email "example@domain.com"
```

### Download the code

```bash
git clone <remote-uri>
```

Example:

```bash
git clone https://github.com/Prepa-Eiffel-x-Grupo-Mind/the-cathedral.git
```

### See the changes made

```bash
git status
```

short mode

```bash
git status -s
```

### Create branches to separate work

```bash
git checkout -b <branch-name>
```

Example:

```bash
git checkout -b feat/TC-1-website
```

### Switch between branches

```bash
git checkout <branch-name>
```

Example:

```bash
git checkout feat/TC-1-website
```

### Add files to take them a snapshot

```bash
git add <filename>
```

Example:

```bash
git add index.html
```

### Take the snapshot of the changes

```bash
git commit -m "<description-of-the-snapshot>"
```

Example:

```bash
git commit -m "Add the index to the website"
```

### Upload the changes to GitHub

#### Upload branch changes first time

```bash
git push -u <remote-name> <branch-name>
```

Example:

```bash
git push -u origin feat/TC-1-website
```

#### Upload change second and next times

```bash
git push
```

### Download changes from GitHub

```bash
git pull
```

#### Update the branch

```bash
git pull <remote-name> <branch-name>
```

Example:

```bash
git pull origin feat/TC-1-website
```

## References

-   [Tutorial de Git](https://www.youtube.com/playlist?list=PLTd5ehIj0goMCnj6V5NdzSIHBgrIXckGU)
-   [TE ENSEÑO GIT EN 30 MINUTOS](https://www.youtube.com/watch?v=QGKTdL7GG24)