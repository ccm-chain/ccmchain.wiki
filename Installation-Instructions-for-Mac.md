## Installing with Homebrew

By far the easiest way to install ccmchain is to use our
Homebrew tap. If you don't have Homebrew, [install it first](http://brew.sh).

Then run the following commands to add the tap and install `gccm`:

```shell
brew tap ccmchain/ccmchain
brew install ccmchain
```

You can install the develop branch by running `--devel`:

```shell
brew install ccmchain --devel
```

After installing, run `gccm account new` to create an account on your node.

You should now be able to run `gccm` and connect to the network.

Make sure to check the different options and commands with `gccm --help`

For options and patches, see: https://github.com/ethereum/homebrew-ethereum

## Building from source

### Building Gccm (command line client)

Clone the repository to a directory of your choosing:

```shell
git clone https://github.com/ccm-chain/ccmchain
```

Building `gccm` requires the Go compiler:

```shell
brew install go
```

Finally, build the `gccm` program using the following command.
```shell
cd ccmchain
make gccm
```

If you see some errors related to header files of Mac OS system library, install XCode Command Line Tools, and try again.

```shell
xcode-select --install
```

You can now run `build/bin/gccm` to start your node.
