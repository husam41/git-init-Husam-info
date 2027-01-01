# git-init-husam

Practice of the full git and GitHub loop.

## Clone URL
https://github.com/husam41/git-init-Husam-info.git

## Pull request
https://github.com/husam41/git-init-Husam-info/pull/1

## Why .env is never committed
.env holds secrets like API keys. If it is committed, it stays in git history and anyone with the repo can read it. So I list it in .gitignore and keep it local.

## Git log

git-init-husam on  main [?] 
❯ git log --oneline --graph
*   dbc85e6 (HEAD -> main, origin/main, origin/HEAD) Merge pull request #1 from husam41/update-intro
|\  
| * 7461ce6 (origin/update-intro, update-intro) Expand intro with learning goal
|/  
* 9934ad4 Add gitignore for env and dependencies
* 48179fb Add intro file

git-init-husam on  main [?] 
❯ 

