
Instructions are adapted from a [Digital Ocean post](https://www.digitalocean.com/community/tutorials/how-to-set-up-and-use-yum-repositories-on-a-centos-6-vps).

## Creating a Repository

```bash
sudo apt install createrepo
mkdir -p repos/rpi_repo
cp lsm9ds1/Release/liblsm9ds1-v0.6.0-alpha-raspberrypi3.rpm repos/rpi_repo/.
createrepo repos/rpi_repo/
```

## Serving the repository

```bash
sudo apt install apache2
systemctl status apache2
sudo ln -s /home/christopher/Documents/repos/rpi-repo /var/www/html/rpi-repo
```

## Updating the Local Repos Packages

You can update the repository packages with the following command.

```bash
cp lsm9ds1/Release/liblsm9ds1-v0.6.0-alpha-raspberrypi3.rpm repos/rpi-repo/.
createrepo --update repos/rpi-repo/
```

## Install Package

You can install a package on the raspberrypi by running the following

```bash
dnf clean all
dnf update
dnf install lsm9ds1
```