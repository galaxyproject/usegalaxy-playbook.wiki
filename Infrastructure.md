# Galaxy Infrastructure
*aka, what does what?*

Resources are generally divided into two domains, **usegalaxy.org resources** for stuff related to running Test/Main, and **galaxyproject.org resources** for all the other services.

**Note:** there is a separate playbook, [infrastructure-playbook](https://github.com/galaxyproject/infrastructure-playbook/) that is responsible for managing most of the non-Galaxy infrastructure, and even some of the low level stuff on Galaxy VMs and nodes. In specific, checking the `inventory` files of the various Ansible "environments" should give you some insight on what does what, if it's not covered in this document.

## usegalaxy.org resources

The following hosts run services for [usegalaxy.org](https://usegalaxy.org) and [test.galaxyproject.org](https://test.galaxyproject.org).

### TACC Hosts

These hosts live under the `.tacc.utexas.edu` domain (but most have aliases under one or more of our domains).  Unless needed for the task you are performing, you should use your own TACC account. See [[Getting Set Up At TACC]].

Admin privileges (for those with access) for all hosts in this section is via sudo. On Galaxy servers, code is installed as `gxsrc` and run as the appropriate (`g2test`/`g2main`) Galaxy user.

| host | login | purpose | aliases |
| --- | --- | --- | --- |
| `galaxy-jump` | your TACC user | "Jump" host to resources inside of TACC, running Ansible, etc. | |
| `galaxy-test` | `g2test`<br/>`gxsrc` | Galaxy Test web, jobs, and database server | [test.galaxyproject.org](https://test.galaxyproject.org/) |
| `galaxy-control` | | RabbitMQ and Slurm controller | |
| `galaxy-cvmfs` | | CVMFS Stratum 1 server | [cvmfs1-tacc0.galaxyproject.org](http://cvmfs1-tacc0.galaxyproject.org/) |
| `galaxy-main` | `g2main`<br/>`gxsrc` | Galaxy Main load balancer | [galaxy-main.usegalaxy.org](https://galaxy-main.usegalaxy.org) |
| `galaxy-main1` | `g2main`<br/>`gxsrc` | Galaxy Main web workers, tusd | [galaxy-main1.usegalaxy.org](https://galaxy-main1.usegalaxy.org) |
| `galaxy-main2` | `g2main`<br/>`gxsrc` | Galaxy Main staging web workers, nginx upload module | [galaxy-main2.usegalaxy.org](https://galaxy-main2.usegalaxy.org) |
| `galaxy-main3` | `g2main`<br/>`gxsrc` | Galaxy Main job handlers, workflow schedulers | |
| `galaxy-main4` | `g2main`<br/>`gxsrc` | Galaxy Main web celery | |
| `galaxy-db` | `g2main` | Galaxy Main database server | |
| `galaxy-vgp` | `g2main`<br/>`gxsrc` | Galaxy VGP server | [vgp.usegalaxy.org](https://vgp.usegalaxy.org/) |

- The per-host Galaxy Main aliases can be useful for testing the state of each VM independently
- The VMs run on TACC's VMWare cluster
- VMs are configured with varying amounts of memory/CPU by purpose
- Galaxy logs are in journald, accessible on the appropriate VM via your TACC user with `journalctl -u galaxy-*`
- Galaxy can be restarted by the `gxsrc` user e.g. `systemctl restart galaxy-main-gunicorn@0` or `galaxyctl-main graceful`

### CVMFS Hosts

These hosts live under the `.galaxyproject.org` domain. CVMFS contents are also reachable via http://datacache.galaxyproject.org/.

| host | login | purpose | virtualization host | aliases |
| --- | --- | --- | --- | --- |
| `cvmfs0-psu0` | `g2test` (update data)<br/>`root` (admin) | [CVMFS release manager (stratum 0)](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `data.galaxyproject.org` CVMFS repo | [westvleteren](#galaxyprojectorg-resources) | |
| `cvmfs0-psu1` | `g2test` (update test)<br/>`g2main` (update main) | [CVMFS release manager (stratum 0)](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `test.galaxyproject.org` and `main.galaxyproject.org` CVMFS repos | [smart3](#galaxyprojectorg-resources) | |
| `cvmfs1-psu0` | `g2test` (snapshot test/data)<br/>`g2main` (snapshot main)<br/>`root` (admin) | [CVMFS replica server (stratum 1)](http://cvmfs.readthedocs.io/en/stable/cpt-replica.html) server for all `*.galaxyproject.org` CVMFS repos | [thumper](#galaxyprojectorg-resources) | |
| `cvmfs1-tacc0` | `g2test` (snapshot test/data)<br/>`g2main` (snapshot main)<br/> | [CVMFS replica server (stratum 1)](http://cvmfs.readthedocs.io/en/stable/cpt-replica.html) server for all `*.galaxyproject.org` CVMFS repos | galaxy-cvmfs.tacc.utexas.edu | |
| `cvmfs1-iu0` | `g2test` (snapshot test/data)<br/>`g2main` (snapshot main)<br/>`centos` (admin) | [CVMFS replica server (stratum 1)](http://cvmfs.readthedocs.io/en/stable/cpt-replica.html) server for all `*.galaxyproject.org` CVMFS repos | [Jetstream](https://jetstream-cloud.org/) @ IU | |

### Distributed Computing Hosts

| host | login | purpose | notes |
| --- | --- | --- | --- |
| `jetstream2.galaxyproject.org` | `rocky` | Pulsar<br/>Slurm controller | [Jetstream2](https://jetstream-cloud.org/) |
| `jetstream2-vgp.galaxyproject.org` | `rocky` | Pulsar for vgp.usegalaxy.org | [Jetstream](https://jetstream-cloud.org/) @ IU |
| `jeltz.galaxyproject.org` | `root` | datacache | Guest of [smart1](#virtualization-hosts) |
| `login3.stampede3.tacc.utexas.edu` | `xcgalaxy` | Pulsar<br/>Test/Main megablast/lastz and manual submissions | [TACC Stampede2](https://www.tacc.utexas.edu/systems/stampede2), login from `galaxy-jump` only |
| `vm030.bridges2.psc.edu` | `xcgalaxy` | Pulsar | [PSC Bridges-2](https://www.psc.edu/resources/bridges-2/), ssh key in pass `psc/xcgalaxy/ssh/private`, globally accessible |
| `login01.expanse.sdsc.edu` | `xgalaxy` | Pulsar | [SDSC Expanse](https://www.sdsc.edu/systems/expanse/index.html), user ssh keys, accessible from galaxy-jump |
| `login01.anvil.rcac.purdue.edu` | `x-xcgalaxy` | Pulsar | [Purdue Anvil](https://www.rcac.purdue.edu/compute/anvil), user ssh keys, globally accessible |

## galaxyproject.org resources

These hosts live under the `.galaxyproject.org` domain.

### Virtualization hosts

All virtualization hosts run [SmartOS](http://smartos.org/) unless otherwise noted.

| host | guests | notes |
| --- | --- | --- |
| `smart1` | `nat1`<br/>`jeltz`<br/>`eddie`<br/>`sentry` | Hosts NAT for private network hosts, datacache server, Test Toolshed, Sentry |
| `smart2` | `radegast` | Hosts Main Toolshed |
| `smart3` | `duvel`<br/>`stats`<br/>`cvmfs0-psu1` | Hosts InfluxDB/Grafana, Galaxy Test CVMFS repo |
| `smart5` | `leeroy`<br/>`jenkins0` | Hosts Jenkins server/worker |
| `thumper.p` | `cvmfs1-psu0`<br/> | Hosts CVMFS stratum 1 |
| `westvleteren.p` | `cvmfs0-psu0`<br/>`westvleteren` | Backups<br/>CVMFS data repo |
| `orval.p` | `orval` | [depot.galaxyproject.org](https://depot.galaxyproject.org) |

### Service Hosts

Our standalone AWS account (`infrastructure@...`) is being phased out in favor of the [Penn State Cloud Program](https://cloud.psu.edu/) due to contract advantages and simplified billing. At this time, you must have a Penn State Access Account (i.e. you must be a PSU employee) to gain access to the AWS Dashboard for these services.

| host | login | purpose | virtualization host | notes |
| --- | --- | --- | --- | --- |
| `newtrail` | `root` (admin) | LDAP<br/>Kerberos KDC<br/>DNS<br/>galaxyproject.org email | EC2 | |
| `artifact` | `root` (admin) | LDAP<br/>Kerberos KDC<br/>DNS<br/>galaxyproject.org email<br/>Website proxies | EC2 | Proxies [galaxyproject.org](https://galaxyproject.org/), [training.galaxyproject.org](https://training.galaxyproject.org/) |
| `duvel` | `root` (admin) | LDAP<br/>Kerberos KDC<br/>DNS | smart3 | |
| `radegast` | `shed`<br/>`gxsrc`<br/>`root` (admin) | Toolshed | `smart2` | [toolshed.g2.bx.psu.edu](https://toolshed.g2.bx.psu.edu/) |
| `eddie` | `shed`<br/>`gxsrc`<br/>`root` (admin) | Test Toolshed | `smart1` | [testtoolshed.g2.bx.psu.edu](https://testtoolshed.g2.bx.psu.edu/) |
| `orval` | `sites`<br/>`depot`<br/>`bioarchive`<br/>`singularity`<br/>`root` (admin) | depot | `orval.p` | [depot.galaxyproject.org](https://depot.galaxyproject.org) |
| `stats` | `root` (admin) | InfluxDB/Grafana | `smart3` | [stats.galaxyproject.org](https://stats.galaxyproject.org/) |
| `sentry` | `root` (admin) | Sentry | `smart1` | [sentry.galaxyproject.org](https://sentry.galaxyproject.org/) |
| `rodenbach` | `root` (admin) | DHCP<br/>TFTP<br/>PSU local network services | metal | |
| `leeroy` | `jenkins`<br/>`root` (admin) | Jenkins server | `smart5` | [jenkins.galaxyproject.org](https://jenkins.galaxyproject.org/) |
| `jenkins0` | `jenkins`<br/>`root` (admin) | Jenkins worker | `smart5` | |

### Non-host Cloud Services

| name | login | purpose | provider |
| --- | --- | --- | --- |
| `wheels` | `galaxy-wheels` IAM user | [wheels.galaxyproject.org](https://wheels.galaxyproject.org/) | S3/CloudFront |
| `docs` | `galaxy-docs` IAM user | [docs.galaxyproject.org](https://docs.galaxyproject.org/) | S3/CloudFront |
| `galaxyproject.org` | `galaxy-hub` IAM user | [galaxyproject.org](https://galaxyproject.org/) | S3/EC2 (`artifact`) |
| `training` | | [training.galaxyproject.org](https://training.galaxyproject.org/) | S3/GitHub Pages (live)<br/>S3/EC2 (`artifact`) (archive) |
| `biostar.usegalaxy.org` | | [biostar.usegalaxy.org](https://biostar.usegalaxy.org/) archive | S3/EC2 (`artifact`) |
| `status` | `infrastructure@galaxyproject.org` | Galaxy services status | [statuspage.io](https://statuspage.io) |