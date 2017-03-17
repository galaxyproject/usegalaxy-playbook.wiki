# Before you begin

For best results (and for it to work at all for Main) you'll need to run from inside TACC. I typically use `galaxy04.tacc.utexas.edu` as my base of operations.

You'll want to perform these steps as your own TACC user. If you don't have a TACC user or are unable to log in to our TACC hosts, create an account at the [TACC Portal](https://portal.tacc.utexas.edu) and send your TACC username to Nate.

First, on your own system, configure SSH agent forwarding by adding the following to your `~/.ssh/config`:

```
Host *.tacc.utexas.edu
    User <your-tacc-username>
    ForwardAgent yes
```

Now `ssh galaxy04.tacc.utexas.edu`.

Install Ansible:

```console
$ virtualenv ansible
$ . ./ansible/bin/activate
(ansible)$ pip install 'virtualenv<2.2'
```

Don't forget to recursively clone the playbook:

```console
$ git clone --recursive https://github.com/galaxyproject/usegalaxy-playbook.git
```