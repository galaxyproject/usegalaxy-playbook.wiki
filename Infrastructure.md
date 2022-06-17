# Galaxy Infrastructure
*aka, what does what?*

Resources are generally divided in to two domains, **usegalaxy.org resources** for stuff related to running Test/Main, and **galaxyproject.org resources** for all the other services.

**Note:** there is a separate playbook, [infrastructure-playbook](https://github.com/galaxyproject/infrastructure-playbook/) that is responsible for managing most of the non-Galaxy infrastructure, and even some of the low level stuff on Galaxy VMs and nodes. In specific, checking the `inventory` files of the various Ansible "environments" should give you some insight on what does what, if it's not covered in this document.

## usegalaxy.org resources

The following hosts run services for [usegalaxy.org](https://usegalaxy.org) and [test.galaxyproject.org](https://test.galaxyproject.org).

### TACC Hosts

These hosts live under the `.tacc.utexas.edu` domain (but most have aliases under one or more of our domains).  Unless needed for the task you are performing, you should use your own TACC account. See [[Getting Set Up At TACC]].

The admin login (for those with access) for all hosts in this section is `root`.

| host | login | purpose | aliases |
| --- | --- | --- | --- |
| `galaxy04` | `g2main` (update main) | [CVMFS release manager (stratum 0)](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `main.galaxyproject.org` CVMFS repo | [cvmfs0-tacc0.galaxyproject.org](https://cvmfs0-tacc0.galaxyproject.org/)<br/>[main-installer.galaxyproject.org](https://main-installer.galaxyproject.org/) |
| `galaxy07` | `g2test`<br/>`gxsrc` | Galaxy Test web, jobs, and database server, data manager server | [test.galaxyproject.org](https://test.galaxyproject.org/)<br/>[test-datamanager.galaxyproject.org](https://test-datamanager.galaxyproject.org/) |
| `galaxy08` | | RabbitMQ and Slurm controller | |
| `galaxy-web-03`<br/>`galaxy-web-04` | `g2main`<br/>`gxsrc` | Galaxy Main job handlers, also handle Pulsar staging for XSEDE resources with uWSGI and the nginx upload module | [galaxy-web-03.galaxyproject.org](https://galaxy-web-03.galaxyproject.org)<br/>[galaxy-web-04.galaxyproject.org](https://galaxy-web-04.galaxyproject.org) |
| `galaxy-web-05`<br/>`galaxy-web-06` | `g2main`<br/>`gxsrc` | Galaxy Main web and FTP servers | [usegalaxy.org](https://usegalaxy.org) ([DNS round robin](https://en.wikipedia.org/wiki/Round-robin_DNS) to both VMs)<br/>[galaxy-web-05.galaxyproject.org](https://galaxy-web-05.galaxyproject.org)<br/>[galaxy-web-06.galaxyproject.org](https://galaxy-web-06.galaxyproject.org) |
| `galaxy-db-02` | `g2main` | Galaxy Main database server | |
| `roundup49`-`roundup64` | `g2test`<br/>`g2main` | Galaxy cluster nodes | |

- The per-host Galaxy Main aliases can be useful for testing the state of each VM independently
- With the exception of `roundup*` (which are bare metal nodes), the VMs run on TACC's VMWare cluster
- VMs are configured with varying amounts of memory/CPU by purpose

### CVMFS Hosts

These hosts live under the `.galaxyproject.org` domain. CVMFS contents are also reachable via http://datacache.galaxyproject.org/.

| host | login | purpose | virtualization host | aliases |
| --- | --- | --- | --- | --- |
| `cvmfs0-tacc0` | `g2main` (update main)<br/>`root` (admin) | [CVMFS release manager (stratum 0)](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `main.galaxyproject.org` CVMFS repo | TACC VMware cluster | [main-installer.galaxyproject.org](https://main-installer.galaxyproject.org/)<br/>alias of [galaxy04](#usegalaxyorg-resources) |
| `cvmfs0-psu0` | `g2test` (update data)<br/>`root` (admin) | [CVMFS release manager (stratum 0)](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `data.galaxyproject.org` CVMFS repo | [westvleteren](#galaxyprojectorg-resources) | |
| `cvmfs0-psu1` | `g2test` (update test) | [CVMFS release manager (stratum 0)](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `test.galaxyproject.org` CVMFS repo | [smart3](#galaxyprojectorg-resources) | [test-installer.galaxyproject.org](https://test-installer.galaxyproject.org/) |
| `cvmfs1-psu0` | `g2test` (snapshot test/data)<br/>`g2main` (snapshot main)<br/>`root` (admin) | [CVMFS replica server (stratum 1)](http://cvmfs.readthedocs.io/en/stable/cpt-replica.html) server for all `*.galaxyproject.org` CVMFS repos | [thumper](#galaxyprojectorg-resources) | |
| `cvmfs1-tacc0` | `g2test` (snapshot test/data)<br/>`g2main` (snapshot main)<br/>`centos` (admin) | [CVMFS replica server (stratum 1)](http://cvmfs.readthedocs.io/en/stable/cpt-replica.html) server for all `*.galaxyproject.org` CVMFS repos | [Jetstream](https://jetstream-cloud.org/) @ TACC | |
| `cvmfs1-iu0` | `g2test` (snapshot test/data)<br/>`g2main` (snapshot main)<br/>`centos` (admin) | [CVMFS replica server (stratum 1)](http://cvmfs.readthedocs.io/en/stable/cpt-replica.html) server for all `*.galaxyproject.org` CVMFS repos | [Jetstream](https://jetstream-cloud.org/) @ IU | |

### Distributed Computing Hosts

| host | login | purpose | notes |
| --- | --- | --- | --- |
| `jetstream2.galaxyproject.org` | `rocky` | Pulsar<br/>Slurm controller | [Jetstream2](https://jetstream-cloud.org/) |
| `jetstream-iu0.galaxyproject.org` | `centos` | Pulsar<br/>Slurm controller | [Jetstream](https://jetstream-cloud.org/) @ IU |
| `jetstream-tacc0.galaxyproject.org` | `centos` | Pulsar<br/>Slurm controller | [Jetstream](https://jetstream-cloud.org/) @ TACC |
| `jeltz.galaxyproject.org` | `root` | datacache | Guest of [smart1](#virtualization-hosts) |
| `login2.stampede2.tacc.utexas.edu` | `xcgalaxy` | Pulsar<br/>Test/Main megablast/lastz and manual submissions | [TACC Stampede2](https://www.tacc.utexas.edu/systems/stampede2), login from `galaxy04` only |
| `vm027.bridges.psc.edu` | `xcgalaxy` | Pulsar<br/>Large memory tools (Trinity, Unicycler, etc.) | [PSC Bridges](https://www.psc.edu/bridges) |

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