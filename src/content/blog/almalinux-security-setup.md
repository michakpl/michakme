---
title: "Notes on security setup of Almalinux 9 instance"
date: "2026-10-22"
excerpt: "TBD"
---

## Create a sudo-enabled user

```shell
adduser USERNAME
```

```shell
passwd USERNAME
```

You will be prompted to provide and repeat new password.

```shell
usermod -aG wheel USERNAME
```

```shell
groups USERNAME
```

```shell
su - USERNAME
```

```shell
sudo ls -l /root
```

## Disable SSH root access

```shell
sudo nano /etc/ssh/sshd_config
```

```text
PermitRootLogin no
```

```shell
sudo sshd -T
```

```shell
sudo systemctl restart sshd
```

## Enable EPEL repository

```shell
sudo dnf install epel-release
sudo dnf clean all
sudo dnf makecache
```

## Enable 2FA

```shell
sudo dnf install google-authenticator qrencode
```

```shell
google-authenticator
```

```shell
sudo nano /etc/pam.d/sshd
```

```text
auth required pam_google_authenticator.so
```

```text
#auth       substack     password-auth
```

```shell
sudo touch /etc/ssh/sshd_config.d/49-2fa.conf
sudo nano /etc/ssh/sshd_config.d/49-2fa.conf
```

```text
UsePAM yes
KbdInteractiveAuthentication yes
AuthenticationMethods publickey,keyboard-interactive
```

```shell
sudo sshd -T
sudo systemctl restart sshd
```
