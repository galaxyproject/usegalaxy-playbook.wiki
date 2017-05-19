Before you begin see [[Getting Set Up At TACC]]

# Test

The branch that Galaxy is running is configured in `stage/group_vars/all.yml`.

Make sure nobody is running a docker container on galaxy04 first...

```sh-session
$ ssh galaxy04.tacc.utexas.edu
$ . ./ansible/bin/activate
$ cd usegalaxy-playbook
$ pass ansible/vault/usegalaxy | ansible-playbook -i stage/inventory galaxy.yml --vault-password-file=/bin/cat
$ git diff     # verify that none of the mutable configs pulled to the playbook are mangled
$ git add -- .
$ git commit -m 'Update Test'
$ git push
```

# Main

## On Branches

The branch that Galaxy is running is configured in `production/group_vars/all.yml`. Most of the time, main runs the latest `release_YY.MM`, but if `dev` commits are needed on Main, we will occasionally create a `usegalaxy` branch from `release_YY.MM` and cherry-pick `dev` commits in to it. If the branch is currently `usegalaxy` and not `release_YY.MM`, you should merge Main's current release branch into `usegalaxy` on Github first.

## Update Procedure

Make sure nobody is running a docker container on galaxy04 first...

```sh-session
$ ssh galaxy04.tacc.utexas.edu
$ . ./ansible/bin/activate
$ cd usegalaxy-playbook
$ pass ansible/vault/usegalaxy | ansible-playbook -i production/inventory galaxy.yml --vault-password-file=/bin/cat
$ git diff     # verify that none of the mutable configs pulled to the playbook are mangled
$ git add -- .
$ git commit -m 'Update Main'
$ git push
```