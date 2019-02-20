# Galaxy Infrastructure
*aka, what does what?*

Resources are generally divided in to two domains, **usegalaxy.org resources** for stuff related to running Test/Main, and **galaxyproject.org resources** for all the other services.

**Note:** there is a separate playbook, [infrastructure-playbook](https://github.com/galaxyproject/infrastructure-playbook/) that is responsible for managing most of the non-Galaxy infrastructure, and even some of the low level stuff on Galaxy VMs and nodes. In specific, checking the `inventory` files of the various Ansible "environments" should give you some insight on what does what, if it's not covered in this document.

## usegalaxy.org resources

The following hosts run services for [usegalaxy.org](https://usegalaxy.org).

### TACC Hosts

These hosts live under the `.tacc.utexas.edu` domain (but most have aliases under one or more of our domains).  Unless needed for the task you are performing, you should use your own TACC account. See [[Getting Set Up At TACC]].

The admin login (for those with access) for all hosts in this section is `root`.

| host | login | purpose | aliases |
| --- | --- | --- | --- |
| `galaxy04` | `g2test` (update test)<br/>`g2main` (update main) | [CVMFS release manager (stratum 0)](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `test.galaxyproject.org` and `main.galaxyproject.org` CVMFS repos | [cvmfs0-tacc0.galaxyproject.org](https://cvmfs0-tacc0.galaxyproject.org/)<br/>[test-installer.galaxyproject.org](https://test-installer.galaxyproject.org/)<br/>[main-installer.galaxyproject.org](https://main-installer.galaxyproject.org/) |
| `galaxy06` | | Grafana and Sentry servers for Test/Main/Sheds | [stats.galaxyproject.org](https://stats.galaxyproject.org/)<br/>[sentry.galaxyproject.org](https://sentry.galaxyproject.org/) |
| `galaxy07` | `g2test` | Galaxy Test web, jobs, and database server, data manager server | [test.galaxyproject.org](https://test.galaxyproject.org/)<br/>[test-datamanager.galaxyproject.org](https://test-datamanager.galaxyproject.org/) |
| `galaxy08` | | RabbitMQ and Slurm controller | |
| `galaxy-web-03`<br/>`galaxy-web-04` | `g2main` | Galaxy Main job handlers, also handle Pulsar staging for XSEDE resources with uWSGI and the nginx upload module | [galaxy-web-03.galaxyproject.org](https://galaxy-web-03.galaxyproject.org)<br/>[galaxy-web-04.galaxyproject.org](https://galaxy-web-04.galaxyproject.org) |
| `galaxy-web-05`<br/>`galaxy-web-06` | `g2main` | Galaxy Main web and FTP servers | [usegalaxy.org](https://usegalaxy.org) ([DNS round robin](https://en.wikipedia.org/wiki/Round-robin_DNS) to both VMs)<br/>[galaxy-web-05.galaxyproject.org](https://galaxy-web-05.galaxyproject.org)<br/>[galaxy-web-06.galaxyproject.org](https://galaxy-web-06.galaxyproject.org) |
| `galaxy-db-02` | `g2main` | Galaxy Main database server | |
| `roundup49`-`roundup64` | `g2test`<br/>`g2main` | Galaxy cluster nodes | |

- The per-host Galaxy Main aliases can be useful for testing the state of each VM independently
- With the exception of `roundup*` (which are bare metal nodes), the VMs run on TACC's VMWare cluster
- VMs are configured with varying amounts of memory/CPU by purpose

### CVMFS Hosts

These hosts live under the `.galaxyproject.org` domain. CVMFS contents are also reachable via http://datacache.galaxyproject.org/.

| host | login | purpose | virtualization host | aliases |
| --- | --- | --- | --- | --- |
| `cvmfs0-tacc0` | `g2test` (update test)<br/>`g2main` (update main)<br/>`root` (admin) | [CVMFS release manager (stratum 0)](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `test.galaxyproject.org` and `main.galaxyproject.org` CVMFS repos | TACC VMware cluster | alias of [galaxy04](#usegalaxyorg-resources) |
| `cvmfs0-psu0` | `g2test` (update data)<br/>`root` (admin) | [CVMFS release manager (stratum 0)](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `data.galaxyproject.org` CVMFS repo | [westvleteren](#galaxyprojectorg-resources) | |
| `cvmfs1-psu0` | `g2test` (snapshot test/data)<br/>`g2main` (snapshot main)<br/>`root` (admin) | [CVMFS replica server (stratum 1)](http://cvmfs.readthedocs.io/en/stable/cpt-replica.html) server for all `*.galaxyproject.org` CVMFS repos | [westvleteren](#galaxyprojectorg-resources) | |
| `cvmfs1-tacc0` | `g2test` (snapshot test/data)<br/>`g2main` (snapshot main)<br/>`centos` (admin) | [CVMFS replica server (stratum 1)](http://cvmfs.readthedocs.io/en/stable/cpt-replica.html) server for all `*.galaxyproject.org` CVMFS repos | [Jetstream](https://jetstream-cloud.org/) @ TACC | |
| `cvmfs1-iu0` | `g2test` (snapshot test/data)<br/>`g2main` (snapshot main)<br/>`centos` (admin) | [CVMFS replica server (stratum 1)](http://cvmfs.readthedocs.io/en/stable/cpt-replica.html) server for all `*.galaxyproject.org` CVMFS repos | [Jetstream](https://jetstream-cloud.org/) @ IU | |

### Distributed Computing Hosts

| host | login | purpose | notes |
| --- | --- | --- | --- |
| `jetstream-iu0.galaxyproject.org` | `centos` | Pulsar<br/>Slurm controller<br/>Docker Swarm manager | [Jetstream](https://jetstream-cloud.org/) @ IU |
| `jetstream-tacc0.galaxyproject.org` | `centos` | Pulsar<br/>Slurm controller<br/>Docker Swarm manager | [Jetstream](https://jetstream-cloud.org/) @ TACC |
| `login5.stampede.tacc.utexas.edu` | `xcgalaxy` | Pulsar<br/>Test/Main megablast/lastz and manual submissions | [TACC Stampede](https://www.tacc.utexas.edu/systems/stampede) |
| `br005.bridges.psc.edu` | `xcgalaxy` | Pulsar<br/>Large memory tools (Trinity, Unicycler, etc.) | [PSC Bridges](https://www.psc.edu/bridges) |

## galaxyproject.org resources

### Virtualization hosts

All virtualization hosts run [SmartOS](http://smartos.org/) unless otherwise noted.

| host | guests | notes |
| --- | --- | --- |
| `smart1` | `nat1` | |
| `smart2` | `status`<br/>`duvel`<br/>`radegast` | Hosts [status.galaxyproject.org](https://status.galaxyproject.org/), Toolsheds |
| `smart3` | new `duvel`<br/>`swarm0`<br/>`swarm1` | Docker Swarm testing |
| `westvleteren.p` | `cvmfs0-psu0`<br/>`cvmfs0-psu1`<br/>`westvleteren` | Backups<br/>CVMFS data<br/>Production Docker Swarm manager |
| `orval.p` | `orval` | [depot.galaxyproject.org](https://depot.galaxyproject.org) |

### Service Hosts

| host | login | purpose | virtualization host | aliases |
| --- | --- | --- | --- | --- |
| `chouffe` | `root` (admin) | LDAP<br/>Kerberos KDC<br/>Authoritative DNS<br/>galaxyproject.org email<br/>[Nagios](https://www.nagios.org/) for PSU services | EC2 | [chouffe.galaxyproject.org/nagios](https://chouffe.galaxyproject.org/nagios/) |
| `delirium` | `root` (admin) | LDAP<br/>Kerberos KDC<br/>Authoritative DNS<br/>Mailing lists<br/>Docs | EC2 | [wheels.galaxyproject.org](https://wheels.galaxyproject.org/)<br/>[docs.galaxyproject.org](https://docs.galaxyproject.org/) |
| `duvel` | `root` (admin) | LDAP<br/>Kerberos KDC<br/>Authoritative DNS<br/>galaxyproject.org email<br/>[Nagios](https://www.nagios.org/) for non-PSU services | smart2 | [duvel.galaxyproject.org/nagios](https://duvel.galaxyproject.org/nagios/) |
| `athena` | `gxsite` (Hub)<br/>`root` (admin) | Hub | EC2 | [galaxyproject.org](https://galaxyproject.org/) |
| `radegast` | `shed`<br/>`root` (admin) | Toolshed<br/>Test Toolshed | `smart2` | [toolshed.g2.bx.psu.edu](https://toolshed.g2.bx.psu.edu/)<br/>[testtoolshed.g2.bx.psu.edu](https://testtoolshed.g2.bx.psu.edu/) |
| `orval` | `sites`<br/>`depot`<br/>`bioarchive`<br/>`singularity`<br/>`root` (admin) | depot | `orval.p` | [depot.galaxyproject.org](https://depot.galaxyproject.org) |
| `rodenbach` | `root` (admin) | DHCP<br/>TFTP<br/>PSU local network services | metal | |