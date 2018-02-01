```
$ ssh galaxy04.tacc.utexas.edu
$ . ./ansible/bin/activate
$ cd usegalaxy-playbook
$ git pull
$ ansible-env testtoolshed update


$ ssh gxsrc@radegast
gxsrc@radegast$ /srv/toolshed/test/venv/bin/pip install --index-url https://wheels.galaxyproject.org/simple/ --extra-index-url https://pypi.python.org/simple/ -r /srv/toolshed/test/server/lib/galaxy/dependencies/pinned-requirements.txt
gxsrc@radegast$ exit
you@wherever$ ssh shed@radegast
shed@radegast$ supervisorctl restart toolshed_test_uwsgi
```
restart step will fail though