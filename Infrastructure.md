# Galaxy Infrastructure
*aka, what does what?*

Resources are generally divided in to two domains, **usegalaxy.org resources** for stuff related to running Test/Main, and **galaxyproject.org resources** for all the other services.

**Note:** there is a separate playbook, [infrastructure-playbook](https://github.com/galaxyproject/infrastructure-playbook/) that is responsible for managing most of the non-Galaxy infrastructure, and even some of the low level stuff on Galaxy VMs and nodes. In specific, checking the `inventory` files of the various Ansible "environments" should give you some insight on what does what, if it's not covered in this document.

## usegalaxy.org resources

The following hosts run services for usegalaxy.org:

- `.tacc.utexas.edu` domain:
  - `galaxy04`: [CVMFS release manager](http://cvmfs.readthedocs.io/en/stable/cpt-repo.html) server for the `test.galaxyproject.org` and `main.galaxyproject.org` CVMFS repos, aliases:
    - [cvmfs0-tacc0.galaxyproject.org](https://cvmfs0-tacc0.galaxyproject.org/)
    - [test-installer.galaxyproject.org](https://test-installer.galaxyproject.org/)
    - [main-installer.galaxyproject.org](https://main-installer.galaxyproject.org/)
  - `galaxy06`: Grafana and Sentry servers for Test/Main/Sheds, aliases:
    - [stats.galaxyproject.org](https://stats.galaxyproject.org/)
    - [sentry.galaxyproject.org](https://sentry.galaxyproject.org/)
  - `galaxy07`: Galaxy Test web, jobs, and database server, data manager server, aliases:
    - [test.galaxyproject.org](https://test.galaxyproject.org/)
    - [test-datamanager.galaxyproject.org](https://test-datamanager.galaxyproject.org/)
  - `galaxy08`: RabbitMQ and Slurm controller
  - `galaxy-web-03` and `galaxy-web-04`: Galaxy Main job handlers, also handle Pulsar staging for XSEDE resources with uWSGI and the nginx upload module, aliases:
    - [galaxy-web-03.galaxyproject.org](https://galaxy-web-03.galaxyproject.org)
    - [galaxy-web-04.galaxyproject.org](https://galaxy-web-04.galaxyproject.org)
  - `galaxy-web-05` and `galaxy-web-06`: Galaxy Main web and FTP servers, aliases:
    - [usegalaxy.org](https://usegalaxy.org) ([DNS round robin](https://en.wikipedia.org/wiki/Round-robin_DNS) to both VMs)
    - [galaxy-web-05.galaxyproject.org](https://galaxy-web-05.galaxyproject.org)
    - [galaxy-web-06.galaxyproject.org](https://galaxy-web-06.galaxyproject.org)
  - `galaxy-db-02`: Galaxy Main database server
  - `roundup49` through `roundup64`: "Bare metal" Galaxy cluster

The per-host Galaxy Main aliases can be useful for testing the state of each VM independently.