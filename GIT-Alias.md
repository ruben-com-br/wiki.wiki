
git config --get-regexp ^alias\.

### View all
```shell
git config --get-regexp ^alias\.
```

```shell
git config --global alias.alias- '!git config --get-regexp ^alias\.'
```

### Create Branch
```shell
# Alias to create and switch to a new feature branch (e.g., feature/123-new-feature)
git config --global alias.brft '!f() { git checkout -b feature/$1; }; f'

# Alias to create and switch to a new fix branch (e.g., fix/123-bug-fix)
git config --global alias.brfx '!f() { git checkout -b fix/$1; }; f'

# Alias to create and switch to a new hotfix branch (e.g., hotfix/123-production-fix)
git config --global alias.brhfx '!f() { git checkout -b hotfix/$1; }; f'
```




### git fetch ; git pull
```shell
git config --global alias.fp '!git fetch && git pull'
```

### outros
```shell
# git checkout homolog
git config --global alias.ch- 'checkout homolog'
git config --global alias.cm- 'checkout main'

# git clone com token
git config --global alias.ct- '!f() { git clone https://ghp_abcdefghijklimno@$1; }; f'

```

