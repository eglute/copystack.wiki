Welcome to the copystack wiki!
Copystack is a utility that can print report of two OpenStack environments (environment A and environment B) and duplicate assets from one environment to the next. Assets like usernames and projects will be re-created with same names from environment A to environment B. Passwords will not be copied from A to B. VMs, images, and volumes will be downloaded from A to a location where copystack is running and uploaded from copystack to environment B. Each step in copystack must be run separately, since some steps take a very long time.

It is highly recommended to run copystack in a VM with a large disk size if you are planning on migrating large VMs, images, or volumes.

* To install and setup copystack: [start here](https://github.com/eglute/copystack/wiki/Installing-and-setting-up-copystack).

* Sample copystack report: [sample report](https://github.com/eglute/copystack/wiki/Sample-Copystack-Report).

* Copystack commands: [all copystack commands](https://github.com/eglute/copystack/wiki/Copystack-Commands).

* Copying standalone Cinder volumes: [copy volumes](https://github.com/eglute/copystack/wiki/Copying-Standalone-Volumes).