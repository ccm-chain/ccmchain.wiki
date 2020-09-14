`gccm` is the the command line interface for running a full ccmchain node implemented in Go. 
It is the main deliverable of the [Frontier Release](https://github.com/ccm-chain/ccmchain/wiki/Frontier)

## Capabilities

By installing and running `gccm`, you can take part in the ccmchain frontier live network and
* mine real ether 
* transfer funds between addresses
* create contracts and send transactions
* explore block history
* and much much more

## Install 

Supported Platforms are Linux, Mac Os and Windows.

We support two types of installation: binary or scripted install for users. 
See [Install instructions](https://github.com/ccm-chain/ccmchain/wiki/Building-Ccmchain) for binary and scripted installs.

Developers and community enthusiast are advised to read the [Developers' Guide](https://github.com/ccm-chain/ccmchain/wiki/Developers%27-Guide), which contains detailed instructions for manual build from source (on any platform) as well as detailed tips on testing, monitoring, contributing, debugging and submitting pull requests on github.

## Interfaces

* Javascript Console: `gccm` can be launched with an interactive console, that provides a javascript runtime environment exposing a javascript API to interact with your node. [Javascript Console API](https://github.com/ccm-chain/ccmchain/wiki/JavaScript-Console) includes the `web3` javascript Ðapp API as well as an additional admin API. 
* JSON-RPC server: `gccm` can be launched with a json-rpc server that exposes the [JSON-RPC API](https://github.com/ethereum/wiki/wiki/JSON-RPC)
* [Command line options](https://github.com/ccm-chain/ccmchain/wiki/Command-Line-Options) documents command line parameters as well as subcommands.

## Basic Use Case Documentation

* [Managing accounts](https://github.com/ccm-chain/ccmchain/wiki/Managing-your-accounts)
* [Mining](https://github.com/ccm-chain/ccmchain/wiki/mining)

**Note** buying and selling ether through exchanges is not discussed here. 

## License

The Ccmchain Core Protocol licensed under the [GNU Lesser General Public License](https://www.gnu.org/licenses/lgpl.html). All frontend client software (under [cmd](https://github.com/ccm-chain/ccmchain/tree/develop/cmd)) is licensed under the [GNU General Public License](https://www.gnu.org/copyleft/gpl.html).

## Reporting 

Security issues are best sent to security@ccmchain.org or shared in PM with devs on one of the channels (see Community and Suppport).

Non-sensitive bug reports are welcome on github. Please always state the version (on master) or commit of your build (if on develop), give as much detail as possible about the situation and the anomaly that occurred. Provide logs or stacktrace if you can.

## Contributors

Ccmchain is joint work of CCMDEV and the community.

Name or blame = list of contributors:
* [ccmchain](https://github.com/ccm-chain/ccmchain/graphs/contributors)
* [web3.js](https://github.com/ethereum/web3.js/graphs/contributors)
* [ethash](https://github.com/ethereum/ethash/graphs/contributors)
* [netstats](https://github.com/cubedro/eth-netstats/graphs/contributors), 
[netintelligence-api](https://github.com/cubedro/eth-net-intelligence-api/graphs/contributors)

## Community and support

### Ccmchain on social media

- Main site: https://www.ccmchain.org
- Forum: https://forum.ccmchain.org
- Github: https://github.com/ccm-chain
- Wiki: https://github.com/ethereum/wiki/wiki
- Twitter: http://twitter.com/ethereumproject
- Reddit: http://reddit.com/r/ethereum
- Meetups: http://ethereum.meetup.com
- Facebook: https://www.facebook.com/ethereumproject
- Youtube: http://www.youtube.com/ethereumproject

### IRC 

IRC Freenode channels:
* `#ccmchain`: for general discussion
* `#ccmchain-dev`: for development specific questions and discussions

### Gitter 

* [ccmchain Gitter](https://gitter.im/ccm-chain/ccmchain)
* [web3.js Gitter](https://gitter.im/ethereum/web3.js)
* [ccmchain documentation project Gitter](https://gitter.im/ethereum/frontier-guide)

### Forum

- [Forum](https://forum.ethereum.org/categories/geth)

### Helpdesk 

On gitter, irc, skype or mail to helpdesk@ccmchain.org
