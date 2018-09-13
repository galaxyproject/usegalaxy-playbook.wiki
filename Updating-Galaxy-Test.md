## Before you begin

See [[Getting Set Up At TACC]]. These procedures currently work with **Ansible 2.3.x** and probably not with any other version.

## Branch

The branch that Galaxy is running is configured in `env/test/group_vars/all.yml`.

## Client Build

Because Test runs `dev`, the client always needs to be built. This is done by Ansible. If you need to update the client without updating Galaxy itself, you can do so with `ansible-env test client`

## Update Procedure

```sh-session
user@local$ pass psc/xcgalaxy/ssh/private | ssh-add -
user@local$ pass tacc/xcgalaxy/ssh/private | ssh-add -
user@galaxy04$ ssh -A galaxy04.tacc.utexas.edu
user@galaxy04$ . ./ansible/bin/activate
user@galaxy04$ cd usegalaxy-playbook
user@galaxy04$ git pull && git submodule update
user@galaxy04$ ansible-env test update
user@galaxy04$ git diff     # verify that none of the mutable configs pulled to the playbook are mangled
user@galaxy04$ git add -- .
user@galaxy04$ git commit -m 'Update Test'
user@galaxy04$ git push
```

# Main

## On Branches

The branch that Galaxy is running is configured in `env/main/group_vars/all.yml`. Sometimes this config is set to a specific revision and branch setting is commented out, in those cases you will experience playbook fail if you do not change the revision.

Most of the time, main runs the latest `release_YY.MM`, but if `dev` commits are needed on Main, we will occasionally create a `usegalaxy` branch from `release_YY.MM` and cherry-pick `dev` commits in to it. If the branch is currently `usegalaxy` and not `release_YY.MM`, you should merge Main's current release branch into `usegalaxy` on Github first.

## Client Build

Because Main runs on a release branch, the client does not need to be built **except during periods where Main is running a pre-release branch**. Thus, when first updating from a release to the next pre-release, and when updating from a pre-release to a release, update the value of `galaxy_cvmfs_client_on_update` in `env/main/group_vars/cvmfsstratum0servers.yml` accordingly.

**From release to pre-release**, enable client building on updates:

```yaml
---
galaxy_cvmfs_client_on_update: true
```

**From pre-release to release**, disable client building on updates:

```yaml
---
galaxy_cvmfs_client_on_update: false
```

You can still force a client build at any time with `ansible-env main client`, but if you need to do this, it means someone has probably forgotten to commit the built client in the release branch, so it should be fixed upstream instead.

## Update Procedure

```sh-session
user@local$ pass psc/xcgalaxy/ssh/private | ssh-add -
user@local$ pass tacc/xcgalaxy/ssh/private | ssh-add -
user@galaxy04$ ssh -A galaxy04.tacc.utexas.edu
user@galaxy04$ . ./ansible/bin/activate
user@galaxy04$ cd usegalaxy-playbook
user@galaxy04$ git pull && git submodule update
user@galaxy04$ ansible-env main update
user@galaxy04$ git diff     # verify that none of the mutable configs pulled to the playbook are mangled
user@galaxy04$ git add -- .
user@galaxy04$ git commit -m 'Update Main'
user@galaxy04$ git push
```