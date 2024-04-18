# Libtins

## Shared / General

### Arch / Aur

```sh
yay -S libtins
```

### Debian

```sh
sudo apt-get install libpcap-dev libssl-dev cmake libboost-dev
```

## Static

Should be possible to create a fully static binary but it always seems to get complicated with `pcap` and `pthread`. For now just spin up a `distrobox` for target machine, build static `libtins` and it should work with just `libpcap` installed on target.

```sh
wget https://github.com/mfontanini/libtins/archive/refs/tags/v4.5.tar.gz
tar xf v4.5.tar.gz
cd libtins-4.5

mkdir build && cd build
cmake -D CMAKE_INSTALL_PREFIX=/usr -D LIBTINS_ENABLE_CXX11=yes -D LIBTINS_BUILD_SHARED=0 ../
make

sudo make install
sudo ldconfig
```

