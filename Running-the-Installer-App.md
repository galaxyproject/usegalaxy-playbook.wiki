# Before you begin

Install Ansible. For best results (and for Main) you'll need to run from inside TACC. For this, I use `galaxy04.tacc.utexas.edu`:

```console
$ virtualenv ansible
$ . ./ansible/bin/activate
(ansible)$ pip install 'virtualenv<2.2'
```

Don't forget to recusively clone the playbook:

```console
$ git clone --recursive https://github.com/galaxyproject/usegalaxy-playbook.git
```

# Test

## Run the installer

Make sure nobody is running a docker container before restarting the service...

```sh-session
$ ssh g2test@cvmfs0-tacc0.galaxyproject.org
$ cvmfs_server transaction test.galaxyproject.org
$ systemctl restart docker.service
$ docker run --rm -v /cvmfs:/cvmfs -p 127.0.0.1:8808:8888 galaxy/test_installer
```

## Install Tools

Go to https://test-installer.galaxyproject.org/ and install tools as normal.

## Fix permissions

Conda can install things with less-than-world-readable permissions, which will cause the Galaxy user to be unable to read them, since the CVMFS client mounts everything as the `cvmfs` user. You can fix this with:

```sh-session
$ find /cvmfs/test.galaxyproject.org/deps/_conda/pkgs /cvmfs/test.galaxyproject.org/deps/_conda/envs -perm -u+r -not -perm -o+r -not -type l -print0 | xargs -0 chmod o+r
$ find /cvmfs/test.galaxyproject.org/deps/_conda/pkgs /cvmfs/test.galaxyproject.org/deps/_conda/envs -perm -u+rx -not -perm -o+rx -not -type l -print0 | xargs -0 chmod o+rx
```

## Finalize CVMFS transaction

Get the latest tag and append `.N` to the tag name, e.g. if latest tag is `galaxy_16.04.04863c8`, the new tag should be `galaxy_16.04.04863c8.1`, followed by `galaxy_16.04.04863c8.2`, etc.

```sh-session
^C (to stop Galaxy)
$ cvmfs_server tag test.galaxyproject.org
$ cvmfs_server publish -a galaxy_16.04.04863c8.1 -m 'Installed/Updated Foo Tool' test.galaxyproject.org
$ logout
```

## Update CVMFS stratum 1 servers, local caches, and restart Galaxy

```sh-session
$ pass ansible/vault/usegalaxy | ansible-playbook -i stage/inventory galaxy.yml --vault-password-file=/bin/cat --tags=no-update
```

# Main

## Run the installer

Make sure nobody is running a docker container before restarting the service...

```sh-session
$ ssh g2main@cvmfs0-tacc0.galaxyproject.org
$ cvmfs_server transaction main.galaxyproject.org
$ systemctl restart docker.service
$ docker run --rm -v /cvmfs:/cvmfs -p 127.0.0.1:8818:8888 galaxy/main_installer
```

## Install Tools

Go to https://main-installer.galaxyproject.org/ and install tools as normal.

## Fix permissions

Conda can install things with less-than-world-readable permissions, which will cause the Galaxy user to be unable to read them, since the CVMFS client mounts everything as the `cvmfs` user. You can fix this with:

```sh-session
$ find /cvmfs/main.galaxyproject.org/deps/_conda/pkgs /cvmfs/main.galaxyproject.org/deps/_conda/envs -perm -u+r -not -perm -o+r -not -type l -print0 | xargs -0 chmod o+r
$ find /cvmfs/main.galaxyproject.org/deps/_conda/pkgs /cvmfs/main.galaxyproject.org/deps/_conda/envs -perm -u+rx -not -perm -o+rx -not -type l -print0 | xargs -0 chmod o+rx
```

## Finalize CVMFS transaction

Get the latest tag and append `.N` to the tag name, e.g. if latest tag is `galaxy_16.04.04863c8`, the new tag should be `galaxy_16.04.04863c8.1`, followed by `galaxy_16.04.04863c8.2`, etc.

```sh-session
^C (to stop Galaxy)
$ cvmfs_server tag main.galaxyproject.org
$ cvmfs_server publish -a galaxy_16.04.04863c8.1 -m 'Installed/Updated Foo Tool' main.galaxyproject.org
$ logout
```

## Update CVMFS stratum 1 servers, local caches, and restart Galaxy

```sh-session
$ pass ansible/vault/usegalaxy | ansible-playbook -i production/inventory galaxy.yml --vault-password-file=/bin/cat --tags=no-update
```