# Build images from local Dockerfile

docker  image  rm  --force  savvii/ubuntu-systemd:noble  savvii/ubuntu-systemd:jammy  savvii/ubuntu-systemd:focal
docker  build  --build-arg UBUNTU_VERSION=24.04  --tag=savvii/ubuntu-systemd:noble .
docker  build  --build-arg UBUNTU_VERSION=22.04  --tag=savvii/ubuntu-systemd:jammy .
docker  build  --build-arg UBUNTU_VERSION=20.04  --tag=savvii/ubuntu-systemd:focal .
docker  tag  savvii/ubuntu-systemd:noble  savvii/ubuntu-systemd:latest
docker  image  ls

# Run

docker  container rm --force satest
docker  run \
  --detach \
  --name satest \
  --security-opt seccomp=unconfined \
  --tmpfs /run \
  --tmpfs /run/lock \
  --volume /sys/fs/cgroup:/sys/fs/cgroup:rw \
  savvii/ubuntu-systemd:noble
docker container ls

# Check Systemctl

docker  exec  satest  systemctl status

# Check Journalctl

docker  exec  satest  journalctl

# Shell

docker  exec  --tty  --interactive  satest  bash

# Publish 

docker  login
docker  push  savvii/ubuntu-systemd:noble
docker  push  savvii/ubuntu-systemd:jammy
docker  push  savvii/ubuntu-systemd:focal
docker  push  savvii/ubuntu-systemd:latest

# Cleanup

docker  container  rm  --force  mhtest
docker  container  ls  --all
docker  image  rm  --force  savvii/ubuntu-systemd:noble  savvii/ubuntu-systemd:jammy  savvii/ubuntu-systemd:focal  savvii/ubuntu-systemd:latest
docker  image  ls
