# Wordpress Static Solution

Wir ändern den Prozess um aufgrund von Outages so schnell wie möglich die Dev Worpdress ans Laufen zu bekommen.

Das bedeutet wir hosten auf einer anderen Maschine (Hetzner Mini VM) eine statische Kopie der Page nebst Calender App ibs ide Main WP Instnaz sicher genug ist.

## User Setup

The User Setup on the remote is as follows

* root has no pw and no authorized_keys
* each admin has ther own sudo account with pw and their own authorized key
  * ssh login only via key
  * pw for sudo
  * they are not part of the docker group and cannot use docker (except via sudo)
* the quitac user has no pw. their authorized keys is only for allowing a remote deploy. longterm they dont have any authorized keys.
  * they have no pw and no sudo rights.
  * they have a docker rootless install.
  * they deploy the applications

As an admin user you can switch to the quitac user with

```console
sudo su quitac
```

To achieve this at the following to `/etc/ssh/sshd_config.d/local.conf`

```ssh
Match User quitac
  DisableForwarding yes
  ForceCommand /home/quitac/deploy.sh
```

Then add a deploy.sh in the quitac with the commands you want to remotly execute i.e. a git pull and docker redeploy and such.
you can then execute this with

``` console
ssh quitac@<sever-address> <arguments>
```

provided your ssh public key has been added to quitacs authorized_keys file.

## Installation

### Docker

After the user setup ist done install [docker](https://docs.docker.com/engine/install/debian/) and install [docker rootless](https://docs.docker.com/engine/security/rootless/) for the quitac user.

Must Have Dependencies that are not clearly installed with the docker rootless install guide:

* slirp4netsns
* docker-ce-rootless-extras
* uidmap
* git
* systemd-container

According to [this part of the documentation](https://docs.docker.com/engine/security/rootless/#unable-to-install-with-systemd-when-systemd-is-present-on-the-system), during installation `sudo su quitac` doe not work. Use `sudo machinectl shell quitac@` instead

Run `sudo loginctl enable linger quitac` and add the follwing to the bashrc

```bash
export XDG_RUNTIME_DIR=/home/quitac/.docker/run
export PATH=/usr/bin:$PATH
export DOCKER_HOST=unix:///run/user/1000/docker.sock
```

Follow [this guide](https://docs.docker.com/engine/security/rootless/#exposing-privileged-ports) to expose the privileged ports to rootless docker.

### Deployment

For every repo deployed you need to generate an ssh key and add the following to the ssh config

```ssh
Host github.com-<REPO-IDENTIFIER>
        Hostname github.com
        IdentityFile=<PATH-TO-SSHKEYFILE>
```

Then on github go to the repo > settings > deploy keys > add new key and add the public key as you would on your own account.

you can then clone with

```bash
git clone github.com-<REPO-IDENTIFIER>:QuITAC/<the-repo>.git
```
