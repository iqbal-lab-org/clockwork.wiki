# Installation

Everything is intended to be run inside a
[Singularity](http://singularity.lbl.gov/) container.
Or you can use Docker.
You can build your own container, or from v0.11.0 onwards, singularity images
are added to the release page, and Docker containers are
available from the container registry
(https://github.com/iqbal-lab-org/clockwork/pkgs/container/clockwork).

## Dependencies

* [Singularity](http://singularity.lbl.gov/) or Docker
* [MySQL](https://www.mysql.com/) (not needed if you want to run pipelines on each sample individually)
* [nextflow](https://www.nextflow.io/)
* debootstrap to build the Singularity container (eg on Ubuntu `sudo apt install debootstrap`)


## Build the Singularity container

Run this from the root of the repository to make the container `clockwork_container.img`:
```
sudo singularity build clockwork_container.img clockwork_container.def
```

IMPORTANT: if the build fails because of mysql errors, then
check that your host does not currently have mysql running.
The errors will look something like this:
```
Errors were encountered while processing:
 mysql-server-8.0
 mysql-server
```
If mysql is running, then it breaks the build (port conflicts).
Look for mysql running like this (on Ubuntu):
```
$ sudo netstat -tulpn
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 127.0.0.1:33060         0.0.0.0:*               LISTEN      738/mysqld
tcp        0      0 127.0.0.1:3306          0.0.0.0:*               LISTEN      738/mysqld
tcp        0      0 127.0.0.53:53           0.0.0.0:*               LISTEN      604/systemd-resolve
... etc
```
If you see `mysqld` in there, then stop it running.
On ubuntu, you can run
```
sudo service mysql stop
```
Other distros may vary.


## Build Docker container

```
sudo docker build --network=host .
```