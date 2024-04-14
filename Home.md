### Basic requirements

- Linux/Windows machine
- 8GB of RAM minimum
- 20GB free disk space, ideally on SSD
- Vagrant
- VirtualBox, VMWare, libvirt, Parallels or Hyper-V

### Getting started

Bringing up development environment is very easy. Simply navigate to project root directory and type `vagrant up`.

### Post-installation

Once everything is ready, you should be dropped back to your shell's ready prompt and have virtual machine running.

Navigate to your system's hosts file (`/etc/hosts` under *nix and `%systemroot%\system32\drivers\etc\hosts` under Windows) and add entries for:
```
127.0.0.1 animebytes.local
127.0.0.1 tracker.animebytes.local
127.0.0.1 mei.animebytes.local
127.0.0.1 status.animebytes.local
```

Navigate to `vagrant/configs/etc/nginx` directory and import certificate named `status.local.pem` in your system's local trust store. For Firefox, you may need to import it manually from Settings page. The self-signed certificate is valid only for domain `status.animebytes.local`

### Using environment

Vagrant exposes these ports on the `localhost` (`127.0.0.1`):
- `6443` for SSL

In order to use the site, simply open your browser on `https://status.animebytes.local:6443`.

For configuring Xdebug with your IDE, see [this](Xdebug) wiki page.

### Debugging, manual changes, further modifications

It might be necessary to log in into Vagrant box from time to time in order to perform some changes. You can simply issue `vagrant ssh` to get into box's shell. The box is provisioned with account `vagrant` with password `vagrant` and passwordless `sudo`.