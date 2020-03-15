Debian/Ubuntu:
shadowsocks-libev is available in the official repository for Debian 9("Stretch"), unstable, Ubuntu 16.10 and later derivatives:

```
apt update
apt install shadowsocks-libev
```

Configure and start the service

# Edit the configuration file
```
nano /etc/shadowsocks-libev/config.json
```

# Edit the default configuration for debian
sudo vim /etc/default/shadowsocks-libev

# Start the service
sudo /etc/init.d/shadowsocks-libev start    # for sysvinit, or
sudo systemctl start shadowsocks-libev      # for systemd