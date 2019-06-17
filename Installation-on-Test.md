# PR-based Installation

## Instructions for tool installation or update requestors:

*Anyone* can request tool installations or updates on [test.galaxyproject.org](https://test.galaxyproject.org/).

1. Fork and clone [usegalaxy-tools](https://github.com/galaxyproject/usegalaxy-tools)
1. Create/activate a virtualenv and `pip install -r requirements.txt`
1. **New tools:**
    1. Fetch desired section **ID** (not name/label) from [Test's integrated_tool_panel.xml](https://github.com/galaxyproject/usegalaxy-playbook/blob/master/env/test/files/galaxy/var/integrated_tool_panel.xml)
    1. Create `test.galaxyproject.org/<repo>.yaml` setting `tool_panel_section_id` from section ID obtained in previous step
1. Run `make TOOLSET=test.galaxyproject.org lint`
1. Run `make TOOLSET=test.galaxyproject.org fix`
1. Commit `test.galaxyproject.org/<repo>.yaml{.lock}`
1. Create a PR against the `master` branch of [usegalaxy-tools](https://github.com/galaxyproject/usegalaxy-tools)
    - Use PR labels as appopriate
    - To aid PR mergers, you can include information on tools in the repo's use of `$GALAXY_SLOTS`, or even PR any needed update(s) to [Test's job_conf.xml](https://github.com/galaxyproject/usegalaxy-playbook/blob/master/env/test/templates/galaxy/config/job_conf.xml.j2) as explained in the "[Determine tool requirements](#determine-tool-requirements)" section once the test installation (via Travis) succeeds (see details below)
1. Once the PR is merged and the tool appears on [test.galaxyproject.org](https://test.galaxyproject.org/), test to ensure the tool works

## Tool installation or update PR mergers

Members of the @galaxyproject/tool-installers group can merge tool installation/update PRs.

1. Review PRs to [usegalaxy-tools](https://github.com/galaxyproject/usegalaxy-tools) and verify that tool(s) to install are acceptable to install
1. Wait for the test installation (via Travis) to complete
1. Review the test installation output to ensure the tool appears to have installed correctly
1. If any tools to install or update use `$GALAXY_SLOTS`:
    1. Check that the tool is assigned to the multi partition in [Test's job_conf.xml](https://github.com/galaxyproject/usegalaxy-playbook/blob/master/env/test/templates/galaxy/config/job_conf.xml.j2)
    1. If any updates are needed, commit them to [Test's job_conf.xml](https://github.com/galaxyproject/usegalaxy-playbook/blob/master/env/test/templates/galaxy/config/job_conf.xml.j2) as explained in the "[Determine tool requirements](#determine-tool-requirements)" section and run `ansible-env test config` as described below (if you have access to do so) or PR the update(s) and request that someone with access merge and run the config playbook (if you do not have access)
1. Merge the PR
1. Watch the post-merge build of [the master branch in Travis](https://travis-ci.org/galaxyproject/usegalaxy-tools/branches) to ensure that the installation completes successfully
1. Ensure the tool is installed (CVMFS Stratum 1 snapshots occur at :00, :15, :30, and :45; larger installs can take a while to transfer)
1. Test to ensure the tool works and (using metrics) is assigned the correct number of slots

# Manual Installation

**You should not use this method except as a last resort.**

Before you begin see [[Getting Set Up At TACC]]

## Run the installer

Make sure nobody is running a docker container before restarting the docker service (e.g. with `docker ps`)...

```sh-session
$ ssh g2test@cvmfs0-tacc0.galaxyproject.org
$ cvmfs_server transaction test.galaxyproject.org
$ docker run --rm -v /cvmfs:/cvmfs -p 127.0.0.1:8808:8888 galaxy/test_installer
```

## Install Tools

Go to https://test-installer.galaxyproject.org/ and install tools as normal.

## Custodial tasks

Conda can install things with less-than-world-readable permissions, which will cause the Galaxy user to be unable to read them, since the CVMFS client mounts everything as the `cvmfs` user. Additionally, it leaves behind tarballs (which Galaxy will complain about) and often fails to make `conda`/`activate`/`deactivate` symlinks in new environments.

Fix this with:

```sh-session
^C (to stop Galaxy)
$ /cvmfs/test.galaxyproject.org/bin/post_install.sh
```

## Finalize CVMFS transaction

Get the latest tag and append `.N` to the tag name, e.g. if latest tag is `galaxy_16.04.04863c8`, the new tag should be `galaxy_16.04.04863c8.1`, followed by `galaxy_16.04.04863c8.2`, etc.

```sh-session
$ cvmfs_server tag test.galaxyproject.org
$ cvmfs_server publish -a galaxy_16.04.04863c8.1 -m 'Installed/Updated Foo Tool' test.galaxyproject.org
$ logout
```

## Determine tool requirements

If the tool wrapper uses `$GALAXY_SLOTS`, edit `env/test/templates/galaxy/config/job_conf.xml.j2` and add an entry for the tool to run on the multi partition, e.g. (copy from from other multi tools):

```xml
    <tools>
        ...
        <!-- resubmit to stampede jobs -->
        ...
        <tool id="SHORT_TOOL_ID" destination="dynamic_local_stampede_select_dynamic_walltime" handler="multi_handlers"  resources="local_or_stampede"/>
    </tools>
```

## Update CVMFS stratum 1 servers, local caches, and restart Galaxy

See the [[Getting Set Up At TACC]] page for the `ansible-env` function.

If a `job_conf.xml` change was *not* made, run:

```sh-session
$ ansible-env test snapshot
$ ansible-env test backup
```

If a `job_conf.xml` change *was* made, run:

```sh-session
$ ansible-env test snapshot --tags=no-restart
$ ansible-env test config
```

## Push backups to playbook

Inspect the mutable configs and push if everything looks good.
```
$ git diff     # verify that none of the mutable configs pulled to the playbook are mangled
$ git add -- .
$ git commit -m 'Update Test mutable configs'
$ git push
```