# Galaxy Infrastructure
*aka, what does what?*

Resources are generally divided in to two domains, **usegalaxy.org resources** for stuff related to running Test/Main, and **galaxyproject.org resources** for all the other services.

**Note:** there is a separate playbook, [infrastructure-playbook](https://github.com/galaxyproject/infrastructure-playbook/) that is responsible for managing most of the non-Galaxy infrastructure, and even some of the low level stuff on Galaxy VMs and nodes. In specific, checking the `inventory` files of the various Ansible "environments" should give you some insight on what does what, if it's not covered in this document.

## usegalaxy.org resources

The following hosts run services for [usegalaxy.org](https://usegalaxy.org).

### TACC Hosts

These hosts live under the `.tacc.utexas.edu` domain (but most have aliases under one or more of our domains).

| host | purpose | aliases |
| --- | --- | --- |
| `galaxy04` | [CVMFS release manager (stratum 0)](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `test.galaxyproject.org` and `main.galaxyproject.org` CVMFS repos | [cvmfs0-tacc0.galaxyproject.org](https://cvmfs0-tacc0.galaxyproject.org/)<br/>[test-installer.galaxyproject.org](https://test-installer.galaxyproject.org/)<br/>[main-installer.galaxyproject.org](https://main-installer.galaxyproject.org/) |
| `galaxy06` | Grafana and Sentry servers for Test/Main/Sheds | [stats.galaxyproject.org](https://stats.galaxyproject.org/)<br/>[sentry.galaxyproject.org](https://sentry.galaxyproject.org/) |
| `galaxy07` | Galaxy Test web, jobs, and database server, data manager server | [test.galaxyproject.org](https://test.galaxyproject.org/)<br/>[test-datamanager.galaxyproject.org](https://test-datamanager.galaxyproject.org/) |
| `galaxy08` | RabbitMQ and Slurm controller | |
|`galaxy-web-03`<br/>`galaxy-web-04` | Galaxy Main job handlers, also handle Pulsar staging for XSEDE resources with uWSGI and the nginx upload module | [galaxy-web-03.galaxyproject.org](https://galaxy-web-03.galaxyproject.org)<br/>[galaxy-web-04.galaxyproject.org](https://galaxy-web-04.galaxyproject.org) |
| `galaxy-web-05`<br/>`galaxy-web-06` | Galaxy Main web and FTP servers | [usegalaxy.org](https://usegalaxy.org) ([DNS round robin](https://en.wikipedia.org/wiki/Round-robin_DNS) to both VMs)<br/>[galaxy-web-05.galaxyproject.org](https://galaxy-web-05.galaxyproject.org)<br/>[galaxy-web-06.galaxyproject.org](https://galaxy-web-06.galaxyproject.org) |
| `galaxy-db-02` | Galaxy Main database server | |
| `roundup49`-`roundup64` | Galaxy cluster nodes | |

- The per-host Galaxy Main aliases can be useful for testing the state of each VM independently
- With the exception of `roundup*` (which are bare metal nodes), the VMs run on TACC's VMWare cluster
- VMs are configured with varying amounts of memory/CPU by purpose

### CVMFS Hosts

These hosts live under the `.galaxyproject.org` domain

| host | purpose | virtualization host | aliases |
| --- | --- | --- | --- |
| `cvmfs0-tacc0` | [CVMFS release manager (stratum 0)](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `test.galaxyproject.org` and `main.galaxyproject.org` CVMFS repos | TACC VMware cluster | alias of [galaxy04](#usegalaxyorg-resources) |
| `cvmfs0-psu0` | [CVMFS release manager (stratum 0)](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `data.galaxyproject.org` CVMFS repo | [westvleteren](#galaxyprojectorg-resources) | |
| `cvmfs1-psu0` | [CVMFS replica server (stratum 1)](http://cvmfs.readthedocs.io/en/stable/cpt-replica.html) server for all `*.galaxyproject.org` CVMFS repos | [westvleteren](#galaxyprojectorg-resources) | |
| `cvmfs1-tacc0` | [CVMFS replica server (stratum 1)](http://cvmfs.readthedocs.io/en/stable/cpt-replica.html) server for all `*.galaxyproject.org` CVMFS repos | [Jetstream](https://jetstream-cloud.org/) @ TACC | |
| `cvmfs1-iu0` | [CVMFS replica server (stratum 1)](http://cvmfs.readthedocs.io/en/stable/cpt-replica.html) server for all `*.galaxyproject.org` CVMFS repos | [Jetstream](https://jetstream-cloud.org/) @ IU | |

## galaxyproject.org resources

### Amazon EC2 Hosts

| host | purpose | aliases |
| --- | --- | --- |
| `chouffe` | [Nagios](https://www.nagios.org/) for PSU services<br/>LDAP<br/>Kerberos KDC<br/>Authoritative DNS<br/>Training Materials<br/>galaxyproject.org email<br/> | Many |

[SmartOS KVM VM](https://wiki.smartos.org/display/DOC/KVM)