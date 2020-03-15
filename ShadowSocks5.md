## ShadowSocks5 Proxy installieren

### Debian/Ubuntu:

shadowsocks-libev is available in the official repository for Debian 9("Stretch"), unstable, Ubuntu 16.10 and later derivatives:

```bash
apt update
apt install shadowsocks-libev
```

### Docker
`shadowsocks-libev` is shipped also in containers, which makes it a great choice if your cloud provider is Docker-ready or if you aim to build a scalable solution.

```bash
docker pull shadowsocks/shadowsocks-libev
docker run -e PASSWORD=<password> -p<server-port>:8388 -p<server-port>:8388/udp -d shadowsocks/shadowsocks-libev
```

More information about the image can be found here.

### GitHub
Build and install the project from source codes.

```bash
apt-get install --no-install-recommends build-essential autoconf libtool \
        libssl-dev gawk debhelper dh-systemd init-system-helpers pkg-config asciidoc \
        xmlto apg libpcre3-dev zlib1g-dev libev-dev libudns-dev libsodium-dev libmbedtls-dev libc-ares-dev automake
git clone https://github.com/shadowsocks/shadowsocks-libev.git
cd shadowsocks-libev
git submodule update --init
./autogen.sh && ./configure && make
sudo make install
```

## Configure and start the service

### Edit the configuration file

```bash
nano /etc/shadowsocks-libev/config.json
```

Edit the default configuration for debian

```bash
nano /etc/default/shadowsocks-libev
```

### Start the service

```bash
/etc/init.d/shadowsocks-libev start    # for sysvinit, or
systemctl start shadowsocks-libev      # for systemd
```

https://community.hetzner.com/tutorials/install-and-configure-danted-proxy-socks5