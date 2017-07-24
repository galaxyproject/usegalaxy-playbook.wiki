Static content (e.g. the welcome page and associated assets) are shared between Test and Main, and can be found in the playbook at:

- [env/common/files/galaxy/static](https://github.com/galaxyproject/usegalaxy-playbook/tree/master/env/common/files/galaxy/static) for copied files
- [env/common/templates/galaxy/static](https://github.com/galaxyproject/usegalaxy-playbook/tree/master/env/common/templates/galaxy/static) for templated files (e.g. welcome.html).

In the cases of both Test and Main, be sure to install Ansible > 2.1 (`pip install --upgrade ansible`).

## Distribution to Test

```console
$ ansible-playbook -i env/test/inventory.static env/test/static.yml
```

## Distribution to Main

```console
$ ansible-playbook -i env/main/inventory.static env/main/static.yml
```