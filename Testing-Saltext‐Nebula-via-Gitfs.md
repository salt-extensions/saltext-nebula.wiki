This is mostly meant as a development workflow, and this guide assumes you already have gitfs setup on your salt master.

Adding the following to /etc/salt/master or /etc/salt/maser.d/gitfs.conf will allow salt-master to pull each component of saltext-nebula into the root file system server from salt://
```
fileserver_backend:
  - git
  - roots

gitfs_remotes:
  - https://github.com/salt-extensions/saltext-nebula.git:
    - name: saltext-nebula-modules
    - root: src/saltext/nebula/modules
    - mountpoint: salt://_modules
    - base: main
    - ref_types:
      - branch
  - https://github.com/salt-extensions/saltext-nebula.git:
    - name: saltext-nebula-states
    - root: src/saltext/nebula/states
    - mountpoint: salt://_states
    - base: main
    - ref_types:
      - branch
  - https://github.com/salt-extensions/saltext-nebula.git:
    - name: saltext-nebula-runners
    - root: src/saltext/nebula/runners
    - mountpoint: salt://_runners
    - base: main
    - ref_types:
      - branch
  - https://github.com/salt-extensions/saltext-nebula.git:
    - name: saltext-nebula-beacons
    - root: src/saltext/nebula/beacons
    - mountpoint: salt://_beacons
    - base: main
    - ref_types:
      - branch

gitfs_refspecs:
  - '+refs/heads/trunk:refs/remotes/origin/base'
  - '+refs/heads/trunk:refs/remotes/origin/main'
  - '+refs/heads/*:refs/remotes/origin/*'
  - '+refs/tags/*:refs/tags/*'
```