# Before you begin

Install Ansible. For best results (and for it to work at all for Main) you'll need to run from inside TACC. For this, I use `galaxy04.tacc.utexas.edu`:

```console
$ virtualenv ansible
$ . ./ansible/bin/activate
(ansible)$ pip install 'virtualenv<2.2'
```

Don't forget to recursively clone the playbook:

```console
$ git clone --recursive https://github.com/galaxyproject/usegalaxy-playbook.git
```