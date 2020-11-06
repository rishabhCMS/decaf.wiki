## 1. KISTI doesn't support HTTPS github push

[link](https://docs.github.com/en/free-pro-team@latest/github/using-git/changing-a-remotes-url)

````console
$ git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
$ git remote -v
# Verify new remote URL
> origin  git@github.com:USERNAME/REPOSITORY.git (fetch)
> origin  git@github.com:USERNAME/REPOSITORY.git (push)
````