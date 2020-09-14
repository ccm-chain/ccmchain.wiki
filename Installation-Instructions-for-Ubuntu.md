## Installing from PPA

```shell
sudo apt-get install software-properties-common
sudo add-apt-repository -y ppa:ccmchain/ccmchain
sudo apt-get update
sudo apt-get install ccmchain
```

If you want to stay on the bleeding edge, install the `ccmchain-unstable` package instead.

After installing, run `gccm account new` to create an account on your node.

You should now be able to run `gccm` and connect to the network.

Make sure to check the different options and commands with `gccm --help`

You can alternatively install only the `gccm` CLI with `apt-get install gccm` if you don't want to install the other utilities (`bootnode`, `evm`, `disasm`, `rlpdump`).

## Building from source

### Building Gccm (command line client)

Clone the repository to a directory of your choosing:

```shell
git clone https://github.com/ccm-chain/ccmchain
```
Install latest distribution of [Go](https://golang.org/) if you don't have it already.

Building `gccm` requires Go and C compilers to be installed:

```shell
sudo apt-get install -y build-essential
```

Finally, build the `gccm` program using the following command.
```shell
cd ccmchain
make gccm
```

You can now run `build/bin/gccm` to start your node.
