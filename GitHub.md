Remove remote-tracking branches that do not correspond to local branches in your repository:
`git branch -r | grep -v 'main' | xargs -l1 git branch -d`