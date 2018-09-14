Before you begin see [[Getting Set Up At TACC]]

## Run the installer

Make sure nobody is running a docker container before restarting the service (e.g. with `docker ps`)...

```sh-session
$ ssh g2main@cvmfs0-tacc0.galaxyproject.org
$ cvmfs_server transaction main.galaxyproject.org
$ docker run --rm -v /cvmfs:/cvmfs -v /galaxy-repl:/galaxy-repl:ro -p 127.0.0.1:8818:8888 galaxy/main_installer
```

## Install Tools

Go to https://main-installer.galaxyproject.org/ and install tools as normal.

## Custodial tasks

Conda can install things with less-than-world-readable permissions, which will cause the Galaxy user to be unable to read them, since the CVMFS client mounts everything as the `cvmfs` user. Additionally, it leaves behind tarballs (which Galaxy will complain about) and often fails to make `conda`/`activate`/`deactivate` symlinks in new environments.

Fix this with:

```sh-session
^C (to stop Galaxy)
$ /cvmfs/main.galaxyproject.org/bin/post_install.sh
```

## Finalize CVMFS transaction

Get the latest tag and append `.N` to the tag name, e.g. if latest tag is `galaxy_16.04.04863c8`, the new tag should be `galaxy_16.04.04863c8.1`, followed by `galaxy_16.04.04863c8.2`, etc.

```sh-session
$ cvmfs_server tag main.galaxyproject.org
$ cvmfs_server publish -a galaxy_16.04.04863c8.1 -m 'Installed/Updated Foo Tool' main.galaxyproject.org
$ logout
```

## Determine tool requirements

If the tool wrapper uses `$GALAXY_SLOTS`, edit `env/main/templates/galaxy/config/job_conf.xml.j2` and add an entry for the tool to run on the multi partition, e.g. (copy from from other multi tools):

```xml
    <tools>
        ...
        <!-- multi/stampede jobs -->
        ...
        <tool id="SHORT_TOOL_ID" destination="dynamic_local_stampede_select_dynamic_walltime" handler="multi_handlers"  resources="local_or_stampede"/>
    </tools>
```

## Update CVMFS stratum 1 servers, local caches, and restart Galaxy

See the [[Getting Set Up At TACC]] page for the `ansible-env` function.

If a `job_conf.xml` change was *not* made, run:

```sh-session
$ ansible-env main snapshot
$ ansible-env main backup
```

If a `job_conf.xml` change *was* made, run:

```sh-session
$ ansible-env main snapshot --tags=no-restart
$ ansible-env main config
```

## Push backups to playbook

Inspect the mutable configs and push if everything looks good.
```
$ ansible-env main update
$ git diff     # verify that none of the mutable configs pulled to the playbook are mangled
$ git add -- .
$ git commit -m 'Update Main mutable configs'
$ git push
```