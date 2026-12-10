# erhai-apt

The APT repository of the Ubuntu build for the OnePlus Pad 3
([erhai-distro](https://github.com/JohnTheFarm3r/erhai-distro)): the
system, the kernel and the hardware support of each release, signed with
the repository's key.

It is published at https://johnthefarm3r.github.io/erhai-apt. A tablet
with release 1.0 or 1.0.1 sets it up once:

```
wget https://johnthefarm3r.github.io/erhai-apt/erhai-repo.deb
sudo apt install ./erhai-repo.deb
sudo apt update && sudo apt install erhai-desktop
```

Later releases come with `sudo apt update && sudo apt full-upgrade`. A new
kernel is flashed with fastboot from a computer, with the boot images
attached to its erhai-distro release; `erhai-kernel` on the tablet gives
the link and the steps. The erhai-distro README has the details.

| Path | Contents |
|---|---|
| `dists/`, `pool/` | the packages and their signed index |
| `erhai-repo.deb` | the package that sets the repository up |
| `erhai-archive-keyring.gpg` | the signing key |
