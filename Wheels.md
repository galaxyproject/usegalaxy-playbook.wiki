* create a PR with that requests the new wheel in the Galaxy Starforge project ([example](https://github.com/galaxyproject/starforge/pull/190))
* check that the corresponding jenkins' [job](https://jenkins.galaxyproject.org/job/starforge-wheels/289/) finished fine 
* copy the wheels to https://wheels.galaxyproject.org/ 

example:
```
$ ssh  sites@depot.galaxyproject.org
$ scp /srv/nginx/depot.galaxyproject.org/root/starforge/wheels/build\-289/*.whl wheels@wheels.galaxyproject.org:/srv/nginx/wheels.galaxyproject.org/packages
```