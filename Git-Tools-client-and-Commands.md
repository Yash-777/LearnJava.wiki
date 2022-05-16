

##### Distributed SCM
One of the nicest features of any Distributed SCM, Git included, is that it's distributed. This means that instead of doing a "checkout" of the current tip of the source code, you do a "clone" of the entire repository.

  **Feature Based Workflow**. Create new branches for each new feature you're working on so you can seamlessly switch back and forth between them, then delete each branch when that feature gets merged into your main line.

| Feature Based Workflow | Bug Fix Workflow |
| :-- | :-- |
| <img src="https://wac-cdn.atlassian.com/dam/jcr:5331fdcb-bfcf-435a-be7e-5b21d75a5531/06%20Create%20a%20branch%20and%20make%20a%20change.svg?cdnVersion=346" width="485px" height="303px"> | <img src="https://wac-cdn.atlassian.com/dam/jcr:5e550e98-3f0a-4a5e-bebc-9438cc1384e8/03%20Use%20a%20Git%20branch%20to%20merge%20a%20file.svg?cdnVersion=346" width="485px" height="303px"> |

----

#### Git Commands

> Git Status: Inspecting a repository

The `git status` command displays the state of the working directory and the staging area. It lets you see which changes have been staged, which haven’t, and which files aren’t being tracked by Git. Status output does not show you any information regarding the committed project history. For this, you need to use `git log`.

The `git log` command displays committed snapshots. It lets you list the project history, filter it, and search for specific changes. While git status lets you inspect the working directory and the staging area, git log only operates on the committed history.

<img src="https://wac-cdn.atlassian.com/dam/jcr:52d530ce-7f51-48e3-920b-a18f776048d3/01.svg?cdnVersion=346" loading="lazy" alt="Git Tutorial: git status vs. git log" width="525px" height="195px">

> Stage Changes as 

 * The `git add` command adds a change in the working directory to the staging area. It tells Git that you want to include updates to a particular file in the next commit. However, git add doesn't really affect the repository in any significant way—changes are not actually recorded until you run `git commit`.

```
git add <file>             git add hello.py
git add <directory>        git add .
```

The `git add` command is used to promote or 'stage' changes to the project that will be stored in a commit. These two commands `git commit` and `git add` are two of the most frequently used.

 * The `git commit` command captures a snapshot of the project's currently staged changes. 

<img src="https://wac-cdn.atlassian.com/dam/jcr:75f75cb6-a6ab-4f0b-ab29-e366914f513c/hero.svg?cdnVersion=346" loading="lazy" alt="Saving changes" width="930px" height="258px">
 * The `git reset` command is used to undo a commit or staged snapshot `git add`.



----

Git Tutorial: git status vs. git log

 * create a new branch from the current one (`git switch -c rebase-to-<new-version>`)
 * rebase the patches (`git rebase -i --onto <component>-<new-version> <component>-<version>`)

----

#### GUI As a Client

 * [Git SCM](https://git-scm.com/about)

 * [Git Bash](https://www.atlassian.com/git/tutorials/git-bash)

     At its core, Git is a set of command line utility programs that are designed to execute on a Unix style command-line environment. Modern operating systems like Linux and macOS both include built-in Unix command line terminals. This makes Linux and macOS complementary operating systems when working with Git. Microsoft Windows instead uses Windows command prompt, a non-Unix terminal environment.


