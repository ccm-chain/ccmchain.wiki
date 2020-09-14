## Installing using pacman

The `gccm` package is available from the [community repo](https://www.archlinux.org/packages/community/x86_64/gccm/).

You can install it using

```shell
pacman -S gccm
```

## Installing from source
Install dependencies
```shell
pacman -S git go gcc
```

Download and build gccm
```shell
git clone https://github.com/ccm-chain/ccmchain
cd ccmchain
make gccm
```