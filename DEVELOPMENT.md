# Build images from local Dockerfile

docker  image  rm  --force  ghcr.io/savvii/docker-systemd:noble  ghcr.io/savvii/docker-systemd:jammy  ghcr.io/savvii/docker-systemd:focal
docker  build  --platform linux/amd64  --build-arg UBUNTU_VERSION=24.04  --tag=ghcr.io/savvii/docker-systemd:noble .
docker  build  --platform linux/amd64  --build-arg UBUNTU_VERSION=22.04  --tag=ghcr.io/savvii/docker-systemd:jammy .
docker  build  --platform linux/amd64  --build-arg UBUNTU_VERSION=20.04  --tag=ghcr.io/savvii/docker-systemd:focal .
docker  tag  ghcr.io/savvii/docker-systemd:noble  ghcr.io/savvii/docker-systemd:latest
docker  image  ls

# Setup (for Linux hosts)

docker  run \
  --rm \
  --privileged \
  --volume /:/host \
  ghcr.io/savvii/docker-systemd:noble  setup

# Run

docker  container rm --force satest
docker  run \
  --detach \
  --name satest \
  --security-opt seccomp=unconfined \
  --tmpfs /run \
  --tmpfs /run/lock \
  --volume /sys/fs/cgroup:/sys/fs/cgroup:ro \
  ghcr.io/savvii/docker-systemd:noble
docker container ls

# Check Systemctl

docker  exec  satest  systemctl status

# Check Journalctl

docker  exec  satest  journalctl

# Shell

docker  exec  --tty  --interactive  satest  bash

# Publish 

docker  login
docker  push  ghcr.io/savvii/docker-systemd:noble
docker  push  ghcr.io/savvii/docker-systemd:jammy
docker  push  ghcr.io/savvii/docker-systemd:focal
docker  push  ghcr.io/savvii/docker-systemd:latest

# Cleanup

docker  container  rm  --force  mhtest
docker  container  ls  --all
docker  image  rm  --force  ghcr.io/savvii/docker-systemd:noble  ghcr.io/savvii/docker-systemd:jammy  ghcr.io/savvii/docker-systemd:focal  ghcr.io/savvii/docker-systemd:latest
docker  image  ls
