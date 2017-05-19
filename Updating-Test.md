# Updating test.galaxyproject.org

Before you begin see [[Getting Set Up At TACC]]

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