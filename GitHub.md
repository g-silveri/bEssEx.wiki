This command deletes local branches that are not "main" or "head" of "upstream" or "origin", and configures the upstream remote to fetch "refs/remotes/upstream/main":
git branch -r | grep -v -E 'upstream/main$|upstream/HEAD$|origin/main$|origin/HEAD$' | xargs git branch -r -d
git config --replace-all remote.upstream.fetch +refs/heads/main:refs/remotes/upstream/main