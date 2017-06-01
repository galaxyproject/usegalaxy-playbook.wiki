Before you begin see [[Getting Set Up At TACC]]

## Run the installer

Make sure nobody is running a docker container before restarting the service (e.g. with `docker ps`)...

```sh-session
$ ssh g2main@cvmfs0-tacc0.galaxyproject.org
$ cvmfs_server transaction main.galaxyproject.org
$ systemctl restart docker.service
$ docker run --rm -v /cvmfs:/cvmfs -p 127.0.0.1:8818:8888 galaxy/main_installer
```

## Install Tools

Go to https://main-installer.galaxyproject.org/ and install tools as normal.

## Custodial tasks

Conda can install things with less-than-world-readable permissions, which will cause the Galaxy user to be unable to read them, since the CVMFS client mounts everything as the `cvmfs` user. You can fix this with:

```sh-session
^C (to stop Galaxy)
$ find /cvmfs/main.galaxyproject.org/deps/_conda/pkgs /cvmfs/main.galaxyproject.org/deps/_conda/envs -perm -u+r -not -perm -o+r -not -type l -print0 | xargs -0 chmod o+r
$ find /cvmfs/main.galaxyproject.org/deps/_conda/pkgs /cvmfs/main.galaxyproject.org/deps/_conda/envs -perm -u+rx -not -perm -o+rx -not -type l -print0 | xargs -0 chmod o+rx
```
Next, clean downloaded tarballs with:

```sh-session
$ /cvmfs/main.galaxyproject.org/deps/_conda/bin/conda clean --tarballs
```

## Finalize CVMFS transaction

Get the latest tag and append `.N` to the tag name, e.g. if latest tag is `galaxy_16.04.04863c8`, the new tag should be `galaxy_16.04.04863c8.1`, followed by `galaxy_16.04.04863c8.2`, etc.

```sh-session
$ cvmfs_server tag main.galaxyproject.org
$ cvmfs_server publish -a galaxy_16.04.04863c8.1 -m 'Installed/Updated Foo Tool' main.galaxyproject.org
$ logout
```

## Update CVMFS stratum 1 servers, local caches, and restart Galaxy

```sh-session
$ pass ansible/vault/usegalaxy | ansible-playbook -i production/inventory galaxy.yml --vault-password-file=/bin/cat --tags=no-update
```