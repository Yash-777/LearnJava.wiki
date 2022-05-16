
Role-Based Codelines. Have a branch that always contains only what goes to production, another that you merge work into for testing, and several smaller ones for day to day work.
#### GUI As a Client

#### Git SCM


 * create a new branch from the current one (`git switch -c rebase-to-<new-version>`)
 * rebase the patches (`git rebase -i --onto <component>-<new-version> <component>-<version>`)