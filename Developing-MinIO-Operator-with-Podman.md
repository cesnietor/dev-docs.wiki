
## Overview
Developing for MinIO Operator requires to have a Kubernetes environment due to the nature of the product itself.\
[Podman](https://docs.podman.io/en/latest/index.html) is an alternative to Docker Desktop (requires subscription). 
With few tweaks and considerations it can be a  good replacement.

Prerequirements:
- [Kind](https://kind.sigs.k8s.io/)
- [MinIO Operator](https://github.com/minio/operator) cloned



## Installing Podman 
If you want the desktop UI experience, install [Podman Desktop for Mac](https://podman-desktop.io/docs/installation/macos-install).\
TL;DR:
```
brew install podman-desktop
```
No CLI: [docs](https://podman.io/getting-started/installation)\
TL;DR: 
```
brew install podman
podman machine init
podman machine start
podman info
```
See [podman machine](https://docs.podman.io/en/latest/markdown/podman-machine.1.html) command docs for more custom configuration like memory, cpu, etc.

## For Podman Desktop
1. Set your Podman machine configuration by creating a new one and start it.\
<img width="421" alt="Screenshot 2023-04-21 at 10 57 56 AM" src="https://user-images.githubusercontent.com/11819101/233703696-e64e8782-d7f0-4921-87d7-8fabdcdc819d.png">\
Refer to Podman Desktop docs for more info.
2. Disable Kubernetes since we'll be using Kind.
3. Disable rootless default config for podman (needed for Kind to work).
```
podman system connection ls
podman system connection default podman-machine-default-root
```
4. (optinal) save an alias like `alias docker="podman"` in your source file e.g. `~/.zshrc`.
5. Create a sym link (alias is not enough)
```
ln -s  /opt/podman/bin/podman /usr/bin/docker
```
##

Follow 






We'll use [Kind](https://kind.sigs.k8s.io/)