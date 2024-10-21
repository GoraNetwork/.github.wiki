## About Gora

[Gora](https://gora.io/ "Gora official website") enables blockchain programs
(smart contracts) to interact with the outside world. Getting financial
information from high-quality providers, extracting arbitrary data from public
pages, calling online APIs or running Web Assembly code off-chain - is all made
possible by Gora. To maintain security and trust, Gora relies on decentralization.
A network of independent Gora nodes executes requested operations in parallel and
certifies the outcome via reliable consensus procedure.

|**Gora structure and workflow overview**|
|:--:|
|<img src="overview.svg" width="500">|

Customers interact with Gora in one of the three roles: investor, node operator
or smart contract developer. An investor purchases Gora tokens and delegates
them to a node operator, receiving a share of rewards accrued from processing
Gora requests. A node operator stakes Gora tokens (their own or investor's) and
runs Gora Node Runner software to process Gora requests and be rewarded in Gora
tokens. A smart contract developer writes applications that make use of Gora
smart contract API. Here you will find detailed documentation for each of these
usage cases.

## Contents

Table of Contents
=================

  * [Running a Gora node](#running-a-gora-node)
     * [Introduction](#introduction)
     * [Prerequisites](#prerequisites)
     * [Getting Started](#getting-started)
     * [Updating or moving your Gora installation](#updating-or-moving-your-gora-installation)
     * [Gora node configuration](#gora-node-configuration)
  * [Developing Algorand applications with Gora](#developing-algorand-applications-with-gora)
     * [Requesting oracle data](#requesting-oracle-data)
     * [Generating Oracle requests and decoding responses off-chain](#generating-oracle-requests-and-decoding-responses-off-chain)
     * [Decoding request responses](#decoding-request-responses)
  * [Troubleshooting your Gora application](#troubleshooting-your-gora-application)
     * [Observer node](#observer-node)
     * [Checking that your application is making request calls](#checking-that-your-application-is-making-request-calls)
     * [Monitoring how your requests are processed](#monitoring-how-your-requests-are-processed)
     * [Diagnosing issues with destination application](#diagnosing-issues-with-destination-application)
  * [Base support](#base-support)
     * [Staking and unstaking](#staking-and-unstaking)
     * [Voting and delivering oracle results](#voting-and-delivering-oracle-results)
     * [Gas and Ether payments](#gas-and-ether-payments)
     * [Setting up a Gora node for Base](#setting-up-a-gora-node-for-base)
     * [Developing with Gora for Base](#developing-with-gora-for-base)

## Running a Gora node

### Introduction

Gora node functionality is provided by *Gora Node Runner (GNR)* sofware that:

  * Monitors blockchain networks for incoming Gora requests
  * Processes Gora requests by querying data sources or running off-chain code
  * Submits the results for consensus verification to Gora smart contracts

The GNR is distributed as a Linux-based [Docker](https://docker.io/ "Docker official website")
image that runs on any docker-enabled customer host or in Amazon cloud as an
[AWS Fargate](https://aws.amazon.com/fargate/ "AWS Fargate official page")
application. GNR is managed via [Gora CLI tool](https://download.goracle.io/ "Gora CLI tool downloads area") -
a self-contained command-line executable that encapsulates all required
functionality for Gora node operators or power users.

|**Gora node operation workflow and options**|
|:--:|
|<img src="node_installation.svg" width="400">|


### Prerequisites

To become a Gora node operator, one should possess the following:

- Ability to work with command-line (CLI) tools and Linux OS in general.
  Advanced customization may require editing of text files in JSON format. If
  you are not comfortable with the above, it is recommended that you enlist
  professional help or get up to speed using resources widely available online.

- A 64-bit x86 Linux host with [Docker](https://docker.io/ "Docker official website")
  installed, or an [AWS](https://aws.amazon.com/ "AWS Official website") account.
  Gora software is not thoroughly tested on Mac OS at this time, but some of its
  users reported success with Linux instrucitons, so others are welcome to
  follow them at their own risk.

- Access to a live API node for each blockchain network they are going to
  support. Gora serves multiple blockchains, such as [Base](https://base.org/)
  and [Algorand](https://algorand.org/) and access options vary per chain. They
  are listed in Appendix 1 at the end of this document. In any case, you can
  always run a blockchain node yourself which many Gora node operators do.

- A funded blockchain account with a wallet connected to it for each supported
  blockchain network. It is used for opting into Gora applications, receiving
  Gora tokens and staking them.

### Getting Started

#### 1) Install required software

  * Install [Docker](https://docs.docker.com/get-docker/ "Docker official installation documentation")
    engine if you want to run your node locally, or [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html "AWS CLI getting started guide")
    if you prefer to run it on [AWS](https://aws.amazon.com/ "Amazon Web Services").
    When using docker, ensure that you are able to use docker as a normal, non-root
    user; usually this requires adding yourself to the `docker` group, then logging
    out and back in.
  * [Download](https://download.gora.io/latest-release/linux/gora) Gora CLI tool.
    To do it with `wget` run: `https://download.gora.io/latest-release/linux/gora -O gora`
  * Make the downloaded binary executable by running `chmod u+x ./gora`

#### 2) Initialize your installation

To kick off the initialization process, run `./gora init`. You will be guided
through the steps with prompts and messages. You can abort the process at any
time by pressing `Ctrl-C`. During initialization, Gora CLI tool will:

  * Create your Gora *participation accounts* on the selected blockchains.
  * For blockchains that require it, link your participation and main accounts,
    and supply it with Gora tokens and currency.
  * Create `~/.gora` configuration file with info on used accounts as well
    as access details for blockcians API nodes that your Gora node will use.

To start over, rename or delete the produced config file `~/.gora`.

**WARNING!** *At no time should you run Gora software as root. If hacked, a program
executed with root priveleges becomes a gateway to complete control of your system.
This makes such software a high-priority target for hackers, which is neither in
Gora's interest nor yours.* **No support** *will be provided for such usage
scenarios.*

*If you run into a permissions issue,* **do NOT use `sudo`** *to force your way
through. For docker-related errors, make sure you have added yourself to `docker`
user group. When adding priveleges to your normal user account is undesirable,
create a new user (e.g. `gora)` with `useradd` command, give it the necessary
permissions and perform all Gora-related operations as that user.*

**Algorand users:** *make sure that your participation account balance is at least*
**10 ALGOs**.  *It should have received them during initialization via Gora web
app that the above process pointed you to. If it has not, simply send 10 ALGOs
to the participation account address using your Algorand wallet.*

#### 3a) Start your Gora node locally

Before continuing, make sure that you have installed Docker and *added yourself
to the `docker` group* on your host. To start your node, execute: `./gora
docker-start`.  When run for the first time, it will pull GNR docker image from
Gora docker registry. As the node launches, it starts logging its progress to
standard output, e.g.:

```
2023-03-30T14:20:45.540Z INFO  Starting Gora Node Runner
2023-03-30T14:20:45.733Z INFO  Version: "1.0.18"
2023-03-30T14:20:45.733Z INFO  Built on: "Thu, 30 Mar 2023 14:20:31 GMT"
2023-03-30T14:20:45.909Z INFO  Revision: "2c8f95ff6de45ef9218739fbc590fcb8bb4d7105"
2023-03-30T14:20:45.909Z INFO  Smart contracts revision: "6e83988464446e288f5cb750581f061c29eb49c3"
2023-03-30T14:20:45.909Z INFO  Docker image: "docker.example.com/goracle-nr:latest-release"
2023-03-30T14:20:45.909Z INFO  Docker image hash: "e16ed958aa5ec11c772951e899a98a2cab95de07b9997ddd53304fcf6b9dd042"
2023-03-30T14:20:46.042Z INFO  Gora network ID: 10000
2023-03-30T14:20:46.144Z INFO  Blockchain server: http://algorand.example.com:4001/
2023-03-30T14:20:46.147Z INFO  Main address: SZH4LXMWE3VROWHH6NC6UERXPHAVM5VFBAVUSGOA5SAQU4KDTM3DPR5T64
2023-03-30T14:20:46.147Z INFO  Participation address: TOSGXN36JZMJ246BJ6BJQERGDWU7HRVQWTJJCZ44NUFZ4OZK7OVUJDQSYM
2023-03-30T14:20:47.144Z INFO  Last blockchain round: 28782146
2023-03-30T14:20:47.275Z INFO  Staked amount: 50000000000 microGORA
2023-03-30T14:20:47.275Z INFO  Deposits: 8455700 microALGO, 62770000 microGORA
2023-03-30T14:20:47.340Z INFO  Oracle sources set up: 25
2023-03-30T14:20:47.343Z INFO  Waiting for next oracle request
....
```
To make the node switch into background upon startup, add `--background` to the
command.  For a quick check of instance's status, use `gora docker-status`. To
inspect instance's logs, use docker log command, e.g.: `docker logs -fn 100
gora-nr`.

#### 3b) Start your Gora Node on AWS

*AWS functionality is currently* **experimental**, *new users are encouraged to
run their nodes locally*. *If you are willing to try running on AWS, execute*
`export GORA_EXPERIMENTAL_MODE=1` *and proceed with caution.*

Running your Gora node on AWS is a lower maintenance option, altough it is not
as flexible or economical as running it locally. To begin, download and install
[AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).
You then should be able start your Gora node right away by running `./gora
aws-start`.  During a first-time execution, several AWS configuration items will
be set up for you, producing an output like:

```
Creating security group "gora-nr-sg"
Creating log group "gora-nr-logs"
Registering task definition "gora-nr-task"
```

Then you should see the kind of output that would appear every time you start
your AWS Gora node up:

```
Startup initiated, task ID: "2468d56dff884c9ca536fb2e537f8928"
```

This means that AWS has been asked to start your node up and it should be online
shortly. You can check its current status by executing `./gora aws-status` which
should eventually produce an output like:

```
State: Running
Started at: 2022-07-04T17:33:08.803Z
Uptime: 2 min.
Task ID: "2468d56dff884c9ca536fb2e537f8928"
```

This confirms your Gora node has been started by AWS. To check up on it, you
can always inspect its logs via AWS web UI or by running `./gora aws-log`.

#### 4) Stop your Gora node

To stop a Gora node running locally in the foreground, hit `Ctrl-C`. If it is
running in the background, execute `./gora docker-stop`. To stop a node on AWS,
run `./gora aws-stop`.

### Updating or moving your Gora installation

Gora CLI tool is updated with `gora update` command. It checks whether there is
a more recent version than the one being run, and if so, offers to upgrade it by
downloading and replacing the `gora` binary. Current binary will be backed up.
GNR is distributed as a docker image, so it will be automatically updated
whenever your Gora node is started. To ensure that you are running the latest
version, simply stop and start your node again.

Your can move your Gora installation to a new server without setting it up from
scratch. Copy the `gora` binary to a new location of your choice and `~/.gora`
configuration file to your home directory on the new server. Make sure you have
Docker installed and enabled for the user that runs Gora node on the new server
as well. When you start your node for the first time at the new location, it may
take some time to fetch the GNR docker image. Make sure not to run multiple nodes
off the same configuration at the same time.

### Gora node configuration

A Gora node configuration is defined by the blockchain accounts it is linked to
as well as various customizations via configuration variables. These are set
during the initialization process described above and usually do not need to
change. But for basic troubleshooting or developer customization purposes, here
is an overview.

Gora config file contains settings specific to your Gora node in JSON format.
When deploying a node to cloud or launching it locally, Gora CLI tool reads this
file and passes its contents to GNR via Docker container environment settings.
This makes local configuration available to GNR without using docker mounts.
The default location of Gora config file is `~/.gora`.

#### Algorand configuration

##### Accounts

To ensure security of operator's staked assets, and partly for historical
reasons, Gora uses not one, but two Algorand accounts:

* *Main account* stakes operator's Gora tokens and receives rewards earned by
  the node. Its private key is never exposed to Gora.

* *Participation account* is created specifically for the use by Gora node and
  linked to the main account with a record on the blockchain. Participation
  account has no access to operator's stake or rewards, except a small amount
  accrued since the last time rewards were claimed.

This keeps staked tokens and most of the rewards safe in the unlikely case that
your GNR instance is compromised.

##### Required variables

For Algorand support, Gora local config file should contain at least the
following settings:

```
{
  "blockchain": {
    "server": "<your Algorand node API URL>",
    "perNetworkConfig": {
      "wGHE2Pwdvd7S12BL5FaOP20EGYesN73ktiC1qzkkit8=": {
        "mnemonic": "<Algorand mnemonic for your participation account>",
        "mainAddr": "<Algorand address of your main account>",
      }
    }
  }
}
```
The `server` variable contains URL of an [Algorand](http://www.algorand.com/ "Algorand official website")
node via which your Gora node interacts with the blockchain. This URL must
contain the protocol prefix as well as port number, e.g.: "http://example.com:4001"
When using standard Algorand node token-based authentication with the default token
value of `aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa`,
nothing needs to be added. To set a custom authentication token, under the
`"blockchain"` subtree add:

```
    "token": "<your Algorand node access token>",
```

**Important!** *Config file access permissions must be set to deny all access to
anyone but the owner. On Linux, this is done by running: `chmod 0600 ~/.gora`.
To protect your account, Gora CLI tool will fail to work otherwise.*

#### How active GNR configuration is determined

GNR is a Docker application that must be able to run in cloud environments.
At the same time, it needs to be easily configurable from a node operator's
local host without needing additional complex or priveledged setup. Hence
node configuration and GNR management is handled by Gora CLI tool.

**Important!** *Despite being a Docker app, GNR is not designed to be started
without Gora CLI tool*

The CLI tool takes the following steps to arrive at active config:

 * Start with the default configuration. It contains core settings built into
   CLI tool executable and is not accessible to the end user.

 * Read config file specified in `GORA_CONFIG_FILE` environment variable.
   File names with no path information are taken to be in home directory,
   relative paths are resolved with respect to current directory. If this
   variable is unset, value of `~/.gora` is assumed.  Result is deep-merged over
   default configuration. If `GORA_CONFIG_FILE` variable is set to empty string,
   nothing is done at this step.

 * Read JSON contained in `GORA_CONFIG` environment variable and deep-merge
   it over output of the previous step to create active config. If this variable
   is undefined or empty, previous step output becomes the active config.

GNR itself follows the same process inside its docker container. But since the
docker image contains no config files, it takes all its config from
`GORA_CONFIG` variable which is set and passed to it by the CLI tool.

## Developing with Gora on EVM-compatible networks

Customer applications interact with Gora by calling Gora smart contracts. At
this time, on EVM-compatible networks there is one such contract which we will
call *Gora main contract*.  Smart contracts can be called from any software, but
we will concentrate on calling Gora from other smart contracts because this is
how you normally use a blockchain oracle.

On EVM-compatible networks, smart contracts are almost always written in
[Solidity](https://soliditylang.org/), so this is the language we will use in
our documentation and examples. For a quick hands-on introduction to using Gora
from your Solidity programs, skip to [Included Solidity examples](#included-solidity-examples).
For a more complete overview as well as API reference, read on.

### Calling Gora

Gora functionality is available as *methods* of the main Gora smart contract.
To start using it, you need to find out Gora main contract address for the
blockchain network you are going to use. The preferred way to do so is by running
`info` command of Gora CLI tool. For example (with irrelevant output removed):
```
$ ./gora info
...
EVM chain "baseSepolia":
  ...
  Gora main contract: "0xaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  ...
EVM chain "baseMainnet":
  ...
  Gora main contract: "0xbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"
...
$
```

Another method, that does not require any tools, is to check the home page of
Gora Explorer for the network in question. For example,
[Gora Explorer for Base mainnet](https://mainnet.base.explorer.gora.io/).
Gora main contract address is shown next to "Gora App" label. The downside
of this method is that it will not work for devloper's test networks that may
be running locally or publically alongside official ones.

With a Gora main contract address, you can create a Gora API Solidity object
and start making Gora calls. For example, read the total staked value in the
system:

```
  address constant goraMainAddr = address(0xaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa);
  Gora gora = Gora(goraMainAddr);
  uint totalStake = gora.totalStake();
```


### Requesting oracle data

Gora requests are made by calling `request` method of the main Gora smart
contract. This contract's address is a part of Gora network configuration
and can be  using `info` command of the Gora CLI tool. For example (with
irrelevant output removed):
```
$ ./gora info
...
Main app ID: 439550742
...
$
```

The `request` method accepts following arguments:

|Name          |ABI Type           |Description
|--------------|-------------------|--------------------------------------|
|`request_args`|`byte[]`           |Encoded request specification         |
|`destination `|`byte[]`           |Encoded destination call specificaiton|
|`type        `|`uint64`           |Request type ID|
|`key         `|`byte[]`           |Unique request key|
|`app_refs    `|`uint64[]`         |app references to pass through to destination|
|`asset_refs  `|`uint64[]`         |asset references to pass through to destination|
|`account_refs`|`address[]`        |account references to pass through to destination|
|`box_refs    `|`(byte[],uint64)[]`|box references to pass through to destination|

#### Encoding request specification

A request specification is an instance of a structured [Algorand ABI type](https://arc.algorand.foundation/ARCs/arc-0004 "Algorand ABI specification").
The exact ABI type depends on the type of oracle request being specified, but it
is always supplied to the request method encoded as a byte string. This allows
Gora to add new request types without changing its smart contracts.

Currently Gora supports three request types:

 * Type #1 - classic requests, querying sources predefined by Gora
 * Type #2 - general URL requests, for arbitrary URLs and advanced data extraction methods
 * Type #3 - off-chain computation requests

At the highest level of Algorand ABI type definition, all of these types have
the following structure:

`tuple(source_spec[], aggregation, user_data)`.

Where:

 * `source_spec[]` - array of source specifications. A single oracle request can query multiple sources.
 * `aggregation: uint32` - how results from the sources are aggregated
   (`0` - no aggregation, `1` - maximum, `2` - minimum, `3` - average).
 * `user_data: byte[]` - any user-supplied data to attach to request and its response

A a source specification is a structured Algorand ABI type instance that
describes an oracle source query.  Its exact ABI type depends on the request
type and is described below.

|**Gora oracle request types**|
|:--:|
|<img src="request_types_0.svg" width="600">|

##### Request type #1 - classic requests

This is the original Gora request type which relies on oracle source definitions
bundled with GNR. Source specifications for requests of this type contain the
following fields:

|Name         |ABI Type         |Description
|-------------|-----------------|------------------------------------|
|`source_id`  |`uint32`         |numeric id of an oracle source      |
|`source_args`|`byte[][]`       |positional arguments to the source  |
|`max_age`    |`uint32`         |maximum age of source data in seconds to be considered valid |

Available sources and arguments applicable to them can be examined by running:
`gora dev-sources`. The list of classic sources is defined by Gora is subject to
extension in future releases.

###### Parametrized sources

To add flexibility to classic requests, certain source properties can be
specified on per-query basis.

For example, if a source provides many pieces of data from the same endpoint, it
is more convenient to let the requester specify the ones they want than to
define a separate source for each. This is achieved by *parametrizing*
`value_path` property. Setting it to `##0` in the oracle source definition will
make Gora nodes take its value from 0'th argument of the request being
served. Parameter placeholders can just as well be placed inside strings where
they will be substituted, e.g. `http://example.com/##2&a=123`.

The following oracle source definition properties can be parametrized: `url`,
`value_path`, `timestamp_path`, `value_type`, `value`, `round_to`, `gateway`.
*Substituted values are always treated as strings*. For example, when supplying a
parameter to set `round_to` field to `5`, the string `"5"` must be used rather than
numeric value of `5`.

##### Request type #2 - general URL requests

This type of oracle request does not depend on a pre-configured list of oracle
sources and allows authentication via third party without compromising
decentralization. Source specifications for requests of this type contain the
following fields:

|Name             |ABI Type |Description
|-----------------|---------|------------------------------------|
|`url`            |`byte[]` |source URL to query
|`auth_Url`       |`byte[]` |authenticator URL
|`value_expr`     |`byte[]` |expression to extract value from response
|`timestamp_expr` |`byte[]` |expression to extract timestamp from response
|`max_age`        |`uint32` |maximum age of data in seconds  to be considered valid
|`value_type`     |`uint8`  |return value type: `0` for string, `1` for number
|`round_to`       |`uint8`  |number of digits to round result to (`0` for no rounding)
|`gateway_url`    |`byte[]` |gateway url (not for general use)
|`reserved_0`     |`byte[]` |reserved for future use
|`reserved_1`     |`byte[]` |reserved for future use
|`reserved_2`     |`uint32` |reserved for future use
|`reserved_3`     |`uint32` |reserved for future use

###### Third-party authentication

General URL requests support using third party services to access sources that
require authentication. For example, a price data feeds provider may protect
their paid endpoints by requiring an access key (password) in URLs. Since
everything stored by the blockchain is public, authentication keys cannot be
held by smart contracts or included in oracle requests. Node operators may
configure their own access keys for some sources, but not in the general case.
Third-party authentication services that issue one-time authentication keys on
per-request basis are designed to fill that gap. When `auth_url` field in the
source specification is filled, Node Runner software will call this URL and
receive a temporary auth key. The authenticator service will check that the node
runner and the oracle request are both eligible to receive it.

###### Data extraction expressions

expressions in `value_expr` and `timestamp_expr` fields follow the format:
`<type>:<expression>`, e.g. `jsonpath:$.data`. The following expression
types are supported:

 * `jsonpath`: JSONPath expression, see: https://datatracker.ietf.org/doc/draft-ietf-jsonpath-base/
 * `xpath`: XPath expression, see: https://www.w3.org/TR/2017/REC-xpath-31-20170321/
 * `regex`: JavaScript regular expression, see: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions
 * `substr`: substring specification, start and end offsets, e.g. `substr:4,11`
 * `bytes`: same as substr, but operates on bytes rather than characters

##### Request type #3 - off-chain computation

For use cases that require even more flexibility, Gora supports oracle requests
that execute user-supplied [Web Assembly](https://webassembly.org/) code. The
code is executed off-chain by Gora network nodes and is subject to resource
limits.

To make use of this feature the developer must write their program using Gora
Off-Chain API in any language that compiles to Web Assembly. Compiled binary is
then made available to Gora network nodes in one of the three ways: verbatim as
a request parameter (for small programs), in on-chain box storage or as a
download at a public URL.


|**Gora off-chain computation workflow**|
|:--:|
|<img src="off_chain.svg" width="500">|


Request specification ABI type for this kind of request has the
following structure:

|Name         |ABI Type    |Description
|-------------|------------|------------------------------------|
|`api_version`|`uint32`    | minimum off-chain API version required
|`spec_type`  |`uint8`     | how executable is  specified (see below)
|`exec_spec`  |`bytes[]`   | executable specification
|`exec_args`  |`bytes[][]` | positional arguments to the executable
|`reserved_0` |`bytes[]`   | reserved for future use
|`reserved_1` |`bytes[]`   | reserved for future use
|`reserved_2` |`uint32`    | reserved for future use
|`reserved_3` |`uint32`    | reserved for future use

`spec_type` value determines what is contained in `exec_spec` as follows:

 * `0` - executable body itself
 * `1` - 8-byte app ID followed by box name for reading from on-chain box storage
 * `2` - URL to fetch the executable from

To get a grasp of Gora Off-Chain API and execution model, start with this example
program: [`example_off_chain_basic.c`](https://github.com/GoraNetwork/developer-quick-start/blob/main/example_off_chain_basic.c "Basic off-chain example C program").
It returns the phrase "Hello world!" as an oracle value and is self-explanatory.
To compile it, install [Clang](https://clang.llvm.org/) C compiler version 12 or newer
and run:
```
clang example_off_chain_basic.c -Os --target=wasm32-unknown-unknown-wasm -c -o example_off_chain_basic.wasm
```

For a more advanced example, featuring URL requests and asynchronous operations,
see: [`example_off_chain_multi_step.c`](https://github.com/GoraNetwork/developer-quick-start/blob/main/example_off_chain_multi_step.c "Advanced multi-step off-chain example C program")

This program does useful work and is extensively commented. It takes a British
postcode as a parameter, queries two data sources, building their URLs
dynamically, and returns current air temperature in the area of said postcode.
This requires two data-retrival operations: getting postcode geographical
coordinates and querying current weather at them.

Because of certain limitations of Web Assembly, programs cannot efficiently
pause while waiting to receive data from extrnal sources such as URLs.  To work
around that, Gora off-chain programs are run in *steps*. Steps are essentially
repeated executions of the program with a shared context that includes current
execution number. A *step* starts when the program's *main function* is called
by the executing node and ends when it returns.

During a step, the program can schedule HTTP(S) requests, possibly using URL
templates that it can fill at run time. When the step ends, these requests are
executed by the Gora node and on their completion, the next step commences. The
program can access request results as well as other node-provided data such as
the number of step currently executing via data structure passed to it as an
argument.

Finishing a step, the program always returns a value which tells the Gora node
what to do next: execute another step, finish successfully or terminate with a
specific error code. For the list of valid return values, see
[`gora_off_chain.h`](https://github.com/GoraNetwork/developer-quick-start/blob/main/gora_off_chain.h)
header file.

To compile this example program, run:
```
clang example_off_chain_multi_step.c -Os --target=wasm32-unknown-unknown-wasm -c -o example_off_chain_multi_step.wasm
```

To execute the compiled binary using Gora CLI and default test destination app, run:
```
gora request --off-chain ./off_chain_example.wasm --args sm14hp
```

##### Multi-value requests and responses

This feature allows requests of type 1 and 2 to fetch multiple pieces of data
from the same source response. Normally, `value_path` property contains a single
expression, so just one value is returned by an oracle request. To return
multiple values, it is possible to specify multiple expressions separated by tab
character. For example: `$.date\t$.time\t$.details.name`. Since an oracle return
value must be a single byte string for the consensus to work, returned pieces of
data are packed into Algorand ABI type - an array of strings:
```
const multiResponse = new Algosdk.ABIArrayDynamicType(Algosdk.ABIType.from("byte[]"));
```
To access individual results, smart contract handling the oracle response must
unpack this ABI type. *N*th string in the array will correspond to the *n*th
expression in the `valuePath` field. **Important:** all returned pieces of data
in such responses are stringified, including numbers. For example, number
`9183` will be returned as ASCII string `"9183"`. Smart contract code handling
the response must make the necessary conversions.

##### Rounding numeric response values

Certain kinds of data, such as cryptocurrency exchange rates, are so volatile
that different Gora nodes are likely to get slightly different results
despite querying them at almost the same time. To achieve consensus between
nodes when using such sources, Gora can round queried values. A source that
supports rounding will have "Round to digits" field when shown with `gora
sources --list` command. Usually, the rounding setting will be parametrized, for
example: "Round to digits: ##3". This means that the number of significant
digits to round to is supplied in parameter with index 3.  The *number must be
provided in string representation*, like all parameters. Rounding will only
affect the fractional part of the rounded number, all integer digits are always
preserved. For example, if rounding parameter is set to "7", the number 123890.7251
will be rounded to 123890.7, but the number 98765430 will remain unaffected.

### Included Solidity examples

The following extensively commented examples are provided as hands-on
documentation and potential templates for your own  applications:

 * [`example_basic.sol`](./example_basic.sol "Example app on Github") -
   querying arbitrary HTTP JSON endpoints

 * [`example_off_chain.sol`](./example_off_chain.sol "Example app on Github") -
   getting data from multiple APIs and processing it with off-chain computation

### Instant start for experienced Solidity developers

> [!CAUTION]
> *If you are not too experienced with Solidity, or just want to run Gora examples
> or experiment modifying them, please skip to the next section.*

Consider source code examples linked in the previous section. Integrate the APIs
exposed in them into your own smart contracts, or deploy an example using your
preferred setup, then modify it to build your app. For deployment, supply *Gora
main smart contract address* as the first argument to the constructor, depending
on the public network you are deploying to:

  * Base Sepolia: `0xcb201275cb25a589f3877912815d5f17f66d4f13`
  * Base Mainnet: `0xd4c99f88095f32df993030d9a6080e3be723f617`

Once deployed, your smart contract should be ready to issue Gora requests and
receive Gora responses. For Base Sepolia, there is currently no fee for Gora
requests. For Base Mainnet, you must have some Gora tokens on the querying
account's balance to pay for requests.

> [!NOTE]
> *To develop your own applications with Gora and to deploy them to production
> networks, you are expected to use tools of your own choice. Gora does not try
> to bind you to any specific EVM toolchain.*

### Setting up local development environment

Following the steps below will set you up with a complete environment for
compiling and deploying Gora smart contract examples.

#### 1. Check operating system compatibility

Open a terminal session and execute: `uname`. If this prints out `Linux`,
continue to the next step. If the output is anything else, you may proceed
at your own risk, but with a non-Unix OS you will almost certainly fail.

#### 2. Clone this repository

Install [Git](https://git-scm.com/) if not already done so, then run:
```
$ git clone https://github.com/GoraNetwork/developer-quick-start
```
You should get an output like:
```
Cloning into 'developer-quick-start'...
remote: Enumerating objects: 790, done.
remote: Counting objects: 100% (232/232), done.
remote: Compressing objects: 100% (145/145), done.
remote: Total 790 (delta 156), reused 159 (delta 85), pack-reused 558 (from 1)
Receiving objects: 100% (790/790), 67.78 MiB | 1.43 MiB/s, done.
Resolving deltas: 100% (469/469), done.
$
```

#### 3. Change to EVM subdirectory and install NPM dependencies

Execute the following two commands:
```
$ cd developer-quick-start/evm
$ npm i
```

You should then see something like this:
```
added 9 packages, and audited 10 packages in 3s
3 packages are looking for funding
  run `npm fund` for details
found 0 vulnerabilities
$
```

If no errors popped up, proceed to the next step.

####  4. Setup target blockchain network

> [!IMPORTANT]
> *Examples can be run on either local built-in blockchain network, or a public
> network such as [Base Sepolia](https://sepolia.basescan.org/). We generally
> recommend using the local network for development and trying things out. But
> for users who do not want to install [Docker](https://docker.io/), have a
> funded public network account and are OK with longer deploy/test iterations,
> the public network option may be preferable.*

##### Option 1: Use local development blockchain network

Run `./start_dev_env`. The script will start up, displaying log output from
local EVM nodes as well as local Gora node. It must be running while you deploy
and run the example scripts. It is the default configuration for running examples,
so no additional setup will be necessary. To terminate the script, ending the
development session, hit, `Ctrl-C`.

##### Option 2: Use a public network

Public network configuration is set via environment variables. For example,
to use Base Sepolia you would execute:
```
$ export GORA_EXAMPLE_EVM_MAIN_ADDR=0xcb201275cb25a589f3877912815d5f17f66d4f13
$ export GORA_EXAMPLE_EVM_API_URL=https://sepolia.base.org
$ export GORA_EXAMPLE_EVM_KEY=./my_base_sepolia_private_hex_key.txt
```
`./my_base_sepolia_private_hex_key.txt` is the example path to a text file
containing private key for the account you want to use for deployment,
in hex form. It can usually be found in account tools section of wallet
software such as Metamask.

The environment variables will be picked up by the example-running script
discussed below. It should be possible to deploy example scripts to any public
EVM network using this method. Deploying to a mainnets is, however, strongly
discouraged for security reasons.

#### Running and modifying the examples

If using local development environment (option 1 in step 4 above), open another
terminal window and change to the same directory in which you started the setup
script. For public network configurtion (option 2 in step 4), please remain in
the same terminal session.

Then execute:
```
./run_example basic
```
or
```
./run_example off_chain
```

This should compile, deploy and run the example, providing detailed information
on the outcome. For further details, consider [Included Solidity examples](#included-solidity-examples)
section above. You are welcome to modify the examples source code and try it
repeating the step above.

### Composition of the development environment

Gora EVM local development environment relies on the following pieces of software:

 * Solidity compiler (`solc` binary). Used to compile examples and potentially
   developer's own code.

 * Geth EVM node software (`geth` binary). Provides local blockchain
   functionality to model master (L1) and slave (L2) EVM networks. Both
   instances of Geth are run in development mode (with `--dev` switch).
   Hardhat is not used because it has shown issues with multiple concurrent
   connections and was lagging behind recent Ethereum forks feature-wise.

 * Gora smart contracts (files with `.compiled` extension), already compiled
   into combined JSON format.

`start_dev_env` script starts Geth instance, deploys Gora smart contracts and
stays in the foreground, displaying log messages from the above as they come.
Contrary to Gora Developer Quick Start package for Algorand, it must be running
at all times to run Gora smart contracts locally. There is no way to start a
Gora node or its local blockchain on-demand on per-example basis.  To end your
development session and terminate the script, hit Ctrl-C in the terminal window
running it.

## Developing Algorand applications with Gora

Customer applications interact with Gora via smart contract calls. For a quick
hands-on introduction to using Gora from your smart contracts, please see Gora
[Developer Quick Start](https://github.com/GoraNetwork/developer-quick-start)
GitHub repository. For a complete reference and instructions on calling Gora
from JavaScript, read on.

### Requesting oracle data

Gora requests are made by calling `request` method of the main Gora smart
contract. This contract's application ID is a part of Gora network
configuration and can be found using `info` command of the Gora CLI tool.
For example (with irrelevant output removed):
```
$ ./gora info
...
Main app ID: 439550742
...
$
```

The `request` method accepts following arguments:

|Name          |ABI Type           |Description
|--------------|-------------------|--------------------------------------|
|`request_args`|`byte[]`           |Encoded request specification         |
|`destination `|`byte[]`           |Encoded destination call specificaiton|
|`type        `|`uint64`           |Request type ID|
|`key         `|`byte[]`           |Unique request key|
|`app_refs    `|`uint64[]`         |app references to pass through to destination|
|`asset_refs  `|`uint64[]`         |asset references to pass through to destination|
|`account_refs`|`address[]`        |account references to pass through to destination|
|`box_refs    `|`(byte[],uint64)[]`|box references to pass through to destination|

#### Encoding request specification

A request specification is an instance of a structured [Algorand ABI type](https://arc.algorand.foundation/ARCs/arc-0004 "Algorand ABI specification").
The exact ABI type depends on the type of oracle request being specified, but it
is always supplied to the request method encoded as a byte string. This allows
Gora to add new request types without changing its smart contracts.

Currently Gora supports three request types:

 * Type #1 - classic requests, querying sources predefined by Gora
 * Type #2 - general URL requests, for arbitrary URLs and advanced data extraction methods
 * Type #3 - off-chain computation requests

At the highest level of Algorand ABI type definition, all of these types have
the following structure:

`tuple(source_spec[], aggregation, user_data)`.

Where:

 * `source_spec[]` - array of source specifications. A single oracle request can query multiple sources.
 * `aggregation: uint32` - how results from the sources are aggregated
   (`0` - no aggregation, `1` - maximum, `2` - minimum, `3` - average).
 * `user_data: byte[]` - any user-supplied data to attach to request and its response

A a source specification is a structured Algorand ABI type instance that
describes an oracle source query.  Its exact ABI type depends on the request
type and is described below.

|**Gora oracle request types**|
|:--:|
|<img src="request_types_0.svg" width="600">|

##### Request type #1 - classic requests

This is the original Gora request type which relies on oracle source definitions
bundled with GNR. Source specifications for requests of this type contain the
following fields:

|Name         |ABI Type         |Description
|-------------|-----------------|------------------------------------|
|`source_id`  |`uint32`         |numeric id of an oracle source      |
|`source_args`|`byte[][]`       |positional arguments to the source  |
|`max_age`    |`uint32`         |maximum age of source data in seconds to be considered valid |

Available sources and arguments applicable to them can be examined by running:
`gora dev-sources`. The list of classic sources is defined by Gora is subject to
extension in future releases.

###### Parametrized sources

To add flexibility to classic requests, certain source properties can be
specified on per-query basis.

For example, if a source provides many pieces of data from the same endpoint, it
is more convenient to let the requester specify the ones they want than to
define a separate source for each. This is achieved by *parametrizing*
`value_path` property. Setting it to `##0` in the oracle source definition will
make Gora nodes take its value from 0'th argument of the request being
served. Parameter placeholders can just as well be placed inside strings where
they will be substituted, e.g. `http://example.com/##2&a=123`.

The following oracle source definition properties can be parametrized: `url`,
`value_path`, `timestamp_path`, `value_type`, `value`, `round_to`, `gateway`.
*Substituted values are always treated as strings*. For example, when supplying a
parameter to set `round_to` field to `5`, the string `"5"` must be used rather than
numeric value of `5`.

##### Request type #2 - general URL requests

This type of oracle request does not depend on a pre-configured list of oracle
sources and allows authentication via third party without compromising
decentralization. Source specifications for requests of this type contain the
following fields:

|Name             |ABI Type |Description
|-----------------|---------|------------------------------------|
|`url`            |`byte[]` |source URL to query
|`auth_Url`       |`byte[]` |authenticator URL
|`value_expr`     |`byte[]` |expression to extract value from response
|`timestamp_expr` |`byte[]` |expression to extract timestamp from response
|`max_age`        |`uint32` |maximum age of data in seconds  to be considered valid
|`value_type`     |`uint8`  |return value type: `0` for string, `1` for number
|`round_to`       |`uint8`  |number of digits to round result to (`0` for no rounding)
|`gateway_url`    |`byte[]` |gateway url (not for general use)
|`reserved_0`     |`byte[]` |reserved for future use
|`reserved_1`     |`byte[]` |reserved for future use
|`reserved_2`     |`uint32` |reserved for future use
|`reserved_3`     |`uint32` |reserved for future use

###### Third-party authentication

General URL requests support using third party services to access sources that
require authentication. For example, a price data feeds provider may protect
their paid endpoints by requiring an access key (password) in URLs. Since
everything stored by the blockchain is public, authentication keys cannot be
held by smart contracts or included in oracle requests. Node operators may
configure their own access keys for some sources, but not in the general case.
Third-party authentication services that issue one-time authentication keys on
per-request basis are designed to fill that gap. When `auth_url` field in the
source specification is filled, Node Runner software will call this URL and
receive a temporary auth key. The authenticator service will check that the node
runner and the oracle request are both eligible to receive it.

###### Data extraction expressions

expressions in `value_expr` and `timestamp_expr` fields follow the format:
`<type>:<expression>`, e.g. `jsonpath:$.data`. The following expression
types are supported:

 * `jsonpath`: JSONPath expression, see: https://datatracker.ietf.org/doc/draft-ietf-jsonpath-base/
 * `xpath`: XPath expression, see: https://www.w3.org/TR/2017/REC-xpath-31-20170321/
 * `regex`: JavaScript regular expression, see: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions
 * `substr`: substring specification, start and end offsets, e.g. `substr:4,11`
 * `bytes`: same as substr, but operates on bytes rather than characters

##### Request type #3 - off-chain computation

For use cases that require even more flexibility, Gora supports oracle requests
that execute user-supplied [Web Assembly](https://webassembly.org/) code. The
code is executed off-chain by Gora network nodes and is subject to resource
limits.

To make use of this feature the developer must write their program using Gora
Off-Chain API in any language that compiles to Web Assembly. Compiled binary is
then made available to Gora network nodes in one of the three ways: verbatim as
a request parameter (for small programs), in on-chain box storage or as a
download at a public URL.


|**Gora off-chain computation workflow**|
|:--:|
|<img src="off_chain.svg" width="500">|


Request specification ABI type for this kind of request has the
following structure:

|Name         |ABI Type    |Description
|-------------|------------|------------------------------------|
|`api_version`|`uint32`    | minimum off-chain API version required
|`spec_type`  |`uint8`     | how executable is  specified (see below)
|`exec_spec`  |`bytes[]`   | executable specification
|`exec_args`  |`bytes[][]` | positional arguments to the executable
|`reserved_0` |`bytes[]`   | reserved for future use
|`reserved_1` |`bytes[]`   | reserved for future use
|`reserved_2` |`uint32`    | reserved for future use
|`reserved_3` |`uint32`    | reserved for future use

`spec_type` value determines what is contained in `exec_spec` as follows:

 * `0` - executable body itself
 * `1` - 8-byte app ID followed by box name for reading from on-chain box storage
 * `2` - URL to fetch the executable from

To get a grasp of Gora Off-Chain API and execution model, start with this example
program: [`example_off_chain_basic.c`](https://github.com/GoraNetwork/developer-quick-start/blob/main/example_off_chain_basic.c "Basic off-chain example C program").
It returns the phrase "Hello world!" as an oracle value and is self-explanatory.
To compile it, install [Clang](https://clang.llvm.org/) C compiler version 12 or newer
and run:
```
clang example_off_chain_basic.c -Os --target=wasm32-unknown-unknown-wasm -c -o example_off_chain_basic.wasm
```

For a more advanced example, featuring URL requests and asynchronous operations,
see: [`example_off_chain_multi_step.c`](https://github.com/GoraNetwork/developer-quick-start/blob/main/example_off_chain_multi_step.c "Advanced multi-step off-chain example C program")

This program does useful work and is extensively commented. It takes a British
postcode as a parameter, queries two data sources, building their URLs
dynamically, and returns current air temperature in the area of said postcode.
This requires two data-retrival operations: getting postcode geographical
coordinates and querying current weather at them.

Because of certain limitations of Web Assembly, programs cannot efficiently
pause while waiting to receive data from extrnal sources such as URLs.  To work
around that, Gora off-chain programs are run in *steps*. Steps are essentially
repeated executions of the program with a shared context that includes current
execution number. A *step* starts when the program's *main function* is called
by the executing node and ends when it returns.

During a step, the program can schedule HTTP(S) requests, possibly using URL
templates that it can fill at run time. When the step ends, these requests are
executed by the Gora node and on their completion, the next step commences. The
program can access request results as well as other node-provided data such as
the number of step currently executing via data structure passed to it as an
argument.

Finishing a step, the program always returns a value which tells the Gora node
what to do next: execute another step, finish successfully or terminate with a
specific error code. For the list of valid return values, see
[`gora_off_chain.h`](https://github.com/GoraNetwork/developer-quick-start/blob/main/gora_off_chain.h)
header file.

To compile this example program, run:
```
clang example_off_chain_multi_step.c -Os --target=wasm32-unknown-unknown-wasm -c -o example_off_chain_multi_step.wasm
```

To execute the compiled binary using Gora CLI and default test destination app, run:
```
gora request --off-chain ./off_chain_example.wasm --args sm14hp
```

##### Multi-value requests and responses

This feature allows requests of type 1 and 2 to fetch multiple pieces of data
from the same source response. Normally, `value_path` property contains a single
expression, so just one value is returned by an oracle request. To return
multiple values, it is possible to specify multiple expressions separated by tab
character. For example: `$.date\t$.time\t$.details.name`. Since an oracle return
value must be a single byte string for the consensus to work, returned pieces of
data are packed into Algorand ABI type - an array of strings:
```
const multiResponse = new Algosdk.ABIArrayDynamicType(Algosdk.ABIType.from("byte[]"));
```
To access individual results, smart contract handling the oracle response must
unpack this ABI type. *N*th string in the array will correspond to the *n*th
expression in the `valuePath` field. **Important:** all returned pieces of data
in such responses are stringified, including numbers. For example, number
`9183` will be returned as ASCII string `"9183"`. Smart contract code handling
the response must make the necessary conversions.

##### Rounding numeric response values

Certain kinds of data, such as cryptocurrency exchange rates, are so volatile
that different Gora nodes are likely to get slightly different results
despite querying them at almost the same time. To achieve consensus between
nodes when using such sources, Gora can round queried values. A source that
supports rounding will have "Round to digits" field when shown with `gora
sources --list` command. Usually, the rounding setting will be parametrized, for
example: "Round to digits: ##3". This means that the number of significant
digits to round to is supplied in parameter with index 3.  The *number must be
provided in string representation*, like all parameters. Rounding will only
affect the fractional part of the rounded number, all integer digits are always
preserved. For example, if rounding parameter is set to "7", the number 123890.7251
will be rounded to 123890.7, but the number 98765430 will remain unaffected.

### Generating Oracle requests and decoding responses off-chain

While Gora's main purpose is to interact with smart contracts, it is sometimes
desirable to access its functionality from normal Linux software. Examples
below will be given in JavaScript, but they can be adapted to any language
supported by the Algorand API, such as Python or Go.

We start by building the request spec ABI type to encode our request. It can
be accomplished in a single call, but will be done in steps here for clarity:

```javascript
const Algosdk = require("algosdk");

const basicTypes = {
  sourceArgList: new Algosdk.ABIArrayDynamicType(Algosdk.ABIType.from("byte[]")),
  sourceId: Algosdk.ABIType.from("uint32"),
  maxAge: Algosdk.ABIType.from("uint32"),
  userData: Algosdk.ABIType.from("byte[]"),
  aggregation: Algosdk.ABIType.from("uint32"),
};

const sourceSpecType = new Algosdk.ABITupleType([
  basicTypes.sourceId,
  basicTypes.sourceArgList,
  basicTypes.maxAge
]);

const requestSpecType = new Algosdk.ABITupleType([
  new Algosdk.ABIArrayDynamicType(sourceSpecType),
  basicTypes.aggregation,
  basicTypes.userData
]);

```

Now we will use `requestSpecType` ABI type that we just created to encode a
hypothetical Oracle request. We will query two sources for USD/EUR price pair
and receive their average value. The data must be no more than an hour old in
both cases. The sources are predefined in Gora with IDs 2 and 5, but one
specifies currencies mnemonically while the other does it numerically:

```javascript
const requestSpec = requestSpecType.encode([
  [
    [ 2, [ Buffer.from("usd"), Buffer.from("eur") ], 3600 ],
    [ 5, [ Buffer.from([ 12 ]), Buffer.from([ 44 ]) ], 3600 ],
  ],
  3, // average it
  Buffer.from("test") // let the receiving smart contract know it's a test
]);

```

Done. The `requestSpec` variable can now be used for `spec` argument when calling
the `request` method for Gora main smart contract.

### Decoding request responses

Results of an oracle request are returned by calling `dest_method` method of the
smart contract specified in `dest_id`. The method gets passed the following two
arguments:

 * `type: uint32` - response type; currently is always `1`.
 * `body: byte[]` - encoded body of the response (details below).

The `body` argument contains an ABI-encoded tuple of the following structure:

 * `byte[]` - request ID. Currently the same as Algorand transaction ID of
   the `request` smart contract call that initiated the request.
 * `address` - address of the account making the request
 * `byte[]` - oracle return value, more details below
 * `byte[]` - data specified in `userData` field of the request
 * `uint32` - result error code, see below
 * `uint64` - bit field with bits corresponding to the request sources;
   if n'th bit is set, the n'th source has failed to yield a valid value.

#### Result error codes

 * `0` - normal result.
 * `1` - result was truncated because it was over the allowed size. Result
         size limit is configured in Node Runner software and depends on
         maximum smart contract arguments size supported by Algorand.

Unless the numeric type has been explicitly specified for the return value, it
will be encoded as a string. If value expression is a JSON path that matches
an object, it will stringified, e.g. `'{ "date": "01-01-2020", "price": 123 }'`.

#### Numeric oracle return values

When returned oracle value is a number, it is encoded into a 17-byte array.
`0`'s byte encodes value type:
 * `0` - empty value (not-a-number, NaN)
 * `1` - positive number
 * `2` - negative number

Bytes `1 - 8` contain the integer part, `9 - 17` - the decimal fraction part,
as big endian uint64's.

For example, `0x021000000000000000ff00000000000000` in memory order (first byte
has 0 offset) decodes as `-16.255`

## Troubleshooting your Gora application

Troubleshooting Gora applications begins with making oracle requests and looking
at how they are handled in each processing phase. For that, we recommend using
Gora CLI tool, a Gora observer node and [Algorand Dapp Flow](https://app.dappflow.org/)
web app. The rest of this section will walk you through setting them up and using
them to trace execution of a Gora request.

### Observer node

Gora observer node is a node set up and running on a Gora network for the purpose
of monitoring requests. An observer node is not required to run continuously or
have any GORA tokens staked. When using [Developer Quick Start](https://github.com/GoraNetwork/developer-quick-start),
setting up an observer node is not necessary because it includes a full Gora node.
Refer to the documentation at the above link for details. For troubleshooting
applications on Algorand testnet or mainnet, if you are not already running
a normal Gora node on the same network, set on up following the Getting Started
section above.

### Checking that your application is making request calls

Now you can find out Algorand address of the application from which you are
making Gora requests. This can be done with [Algorand Dapp Flow Explorer](https://app.dappflow.org/explorer/home):
enter your application ID into the search box and press Enter which should take
you to application transactions page. The address should be displayed under
"Application account" label.

Make sure you have set up your observer node as its configuration is used by
Gora CLI tool. Now run the tool to find out Gora main smart contract ID:
```
$ gora info
```
You should get output containing a string like:
```
Main app ID: 439550742
```

Now you can use Dapp Flow to check that oracle request calls are being made from
your application to correct Gora smart contract. Try running your app, then search
on Dapp Flow for transactions to Gora main app ID. There must be an application call
transaction from your app address just made.

### Monitoring how your requests are processed

Once your Gora request call gets stored on the blockchain, it is up for detection
and processing by Gora nodes. That including your observer node, which you will
now utilize to monitor processing of your requests. If you are not using
[Developer Quick Start](https://github.com/GoraNetwork/developer-quick-start),
you will need to enable debug output on your node. Open your node config file
(`~/.gora` by default) and under `"deployment"` section add the following lines:
```
    "logLevel": 5
```
Make sure to add a comma to the previous line if there is one or you will get
a config syntax error when trying to start the node. Restart the node if it is
already running.

If your observer node hasn't been running, start it
now and keep an eye on its log messages: either by running it in the foreground or
by tailing logs with `docker logs -f <node container name>`.

Now when your Gora blockchain app makes another request, you should see your node
pick up the request and log detailed messages on various phases of its processing.
For example, with a General URL request:

```
2023-12-10T20:46:54.432Z DEBUG Handling call "main#1003.request" from "Z7PANAMW2I7MEHTTT24U2G5UJXUSIO6QORYCJV6YVZZQNBVQ2Z22C4P5XI", round "81754"
2023-12-10T20:46:54.441Z INFO  Processing oracle request "JHPCPIL4BP2GN5F7PQRAJEC6MBRHYMVALUZMMDZL7AWXGNZZATWA", destination: "1516.handle_oracle_url"
2023-12-10T20:46:54.441Z DEBUG Querying URL source: "https://coinmarketcap.com/currencies/bnb/, "regex:>BNB is (?:up|down) ([.0-9]+)% in the last 24 hours, "", ""
2023-12-10T20:46:54.507Z DEBUG Fetching "https://coinmarketcap.com/currencies/bnb/", time limit (ms): 5000, size limit (bytes): 1048576
2023-12-10T20:46:54.548Z DEBUG Querying URL source: "https://coinmarketcap.com/currencies/solana/, "regex:>Solana is (?:up|down) ([.0-9]+)% in the last 24 hours, "", ""
2023-12-10T20:46:54.627Z DEBUG Fetching "https://coinmarketcap.com/currencies/solana/", time limit (ms): 5000, size limit (bytes): 1048576
2023-12-10T20:46:54.865Z DEBUG Fetched "https://coinmarketcap.com/currencies/solana/", "315317" bytes, starting with: "<!DOCTYPE html><html"...
2023-12-10T20:46:54.886Z DEBUG Result #1, source "https://coinmarketcap.com/currencies/solana/": "6.41", for "JHPCPIL4BP2GN5F7PQRAJEC6MBRHYMVALUZMMDZL7AWXGNZZATWA"
2023-12-10T20:46:55.342Z DEBUG Decoding gzip
2023-12-10T20:46:55.360Z DEBUG Fetched "https://coinmarketcap.com/currencies/bnb/", "335244" bytes, starting with: "<!DOCTYPE html><html"...
2023-12-10T20:46:55.363Z DEBUG Result #0, source "https://coinmarketcap.com/currencies/bnb/": "0.53", for "JHPCPIL4BP2GN5F7PQRAJEC6MBRHYMVALUZMMDZL7AWXGNZZATWA"
2023-12-10T20:46:55.364Z DEBUG Result for "JHPCPIL4BP2GN5F7PQRAJEC6MBRHYMVALUZMMDZL7AWXGNZZATWA": 6.41 (number, aggregation: "2")
2023-12-10T20:46:55.377Z DEBUG Using seed: "0x1ea6cbe0dac0d99beb3903648fc155327c93c870c08106a9b66a7b271e7345d3"
2023-12-10T20:46:55.383Z DEBUG Alloted "1000004424" vote(s) for "JHPCPIL4BP2GN5F7PQRAJEC6MBRHYMVALUZMMDZL7AWXGNZZATWA", zIndex: "1"
2023-12-10T20:46:55.403Z DEBUG Creating verify txn to vote on "JHPCPIL4BP2GN5F7PQRAJEC6MBRHYMVALUZMMDZL7AWXGNZZATWA": { suggestedParams: { flatFee: true, fee: 0, firstRound: 81755, lastRound: 81764, genesisID: 'sandnet-v1', genesisHash: 'RXrzSgzbMh2FXnMJPwqL2UGeyIdbiks2G1oUvDS7fA8=', minFee: 1000 }, from: 'GBS6GNRJIOD3SFHQGCXT7QBUF2V6G7HHG7J3M3XYSAF57FIN4RN53DTRTU', appIndex: 1003, appArgs: [ '0x23fd2961', '0x8944db7ce5abc02130dcc5bb96ee1c8a7c3a1ee8022b0bfb81b28581764b4695f60dfcaf9ffe2193f538c0df2d43e7b4a9f85a0f4cc12e4dd5d2df8bb0d1f034', '0xd50e00ddaa15a2f5181e46c3910100df4c5808230eef87df14d56ea5a7d40b4a468c5c656f3ec347a5344dc267df2aab6fdc92d711649fe692804c1614b98e47112b67866010c6ac1de6bcf26a51f609', '0x1ea6cbe0dac0d99beb3903648fc155327c93c870c08106a9b66a7b271e7345d3', '0x0000000000000001', '0x0000000000000002', '0x0000000000000003', '0x0000000000000001', '0xb3cf668b6f5b53016300c0f95dbd981ef336588d3753ae4bf77b29132afefb78', '0x55e47eeb0b4579748653a796eace4ac2b87a836e30375e2b1a1bdcc81dce86bf978a7fa15bc7d7446919fe923abdb361de0bdf61252fd8db49e805e0f17ec563000000003b9ab8b8000000e8d4a51000000000000000000a0000000000000000d9fd2c74d7ff4f2eaf66d681a0f53f9368213eac7b75719ad7aa2e96461d2a5a80', '0x0000000000000004' ], accounts: [ 'YHZYUAYUIYNXFMLK5WZ7PYGHVQUIEYULHAKGF5MCYSG76OYP2TYT2WQZRM', '3ACWF4HKPTGU555RKFF6KETS56EOEBO4OSL4BTS46XDHHIHPTNOBY4TRSU', 'TRWQJHM24P64L2XY35IFCQ4DXGMBBVKB5VP6IVDRSQYN22R2VTBHTR7JB4', '3H6SY5GX75HS5L3G22A2B5J7SNUCCPVMPN2XDGWXVIXJMRQ5FJNAF6XE4Y' ], foreignApps: [ 1009 ], boxes: [ { appIndex: 1003, name: '0xb3cf668b6f5b53016300c0f95dbd981ef336588d3753ae4bf77b29132afefb78' }, { appIndex: 1003, name: '0x55e47eeb0b4579748653a796eace4ac2b87a836e30375e2b1a1bdcc81dce86bf' }, { appIndex: 1009, name: '0x978a7fa15bc7d7446919fe923abdb361de0bdf61252fd8db49e805e0f17ec563' } ], onComplete: 0 }
2023-12-10T20:46:55.407Z DEBUG Blockchain-voting on "JHPCPIL4BP2GN5F7PQRAJEC6MBRHYMVALUZMMDZL7AWXGNZZATWA", seed: "0x1ea6cbe0dac0d99beb3903648fc155327c93c870c08106a9b66a7b271e7345d3" (real), VRF proof: "0xd50e00ddaa15a2f5181e46c3910100df4c5808230eef87df14d56ea5a7d40b4a468c5c656f3ec347a5344dc267df2aab6fdc92d711649fe692804c1614b98e47112b67866010c6ac1de6bcf26a51f609", VRF result: "0x8944db7ce5abc02130dcc5bb96ee1c8a7c3a1ee8022b0bfb81b28581764b4695f60dfcaf9ffe2193f538c0df2d43e7b4a9f85a0f4cc12e4dd5d2df8bb0d1f034", request round: "81754", round window: "81755" - "81764"
2023-12-10T20:46:55.418Z DEBUG Calling "voting#1009.vote" by "YHZYUAYUIYNXFMLK5WZ7PYGHVQUIEYULHAKGF5MCYSG76OYP2TYT2WQZRM", id: "68b5c889528b142a", args: { suggestedParams: { flatFee: true, fee: 2000, firstRound: 81755, lastRound: 81764, genesisID: 'sandnet-v1', genesisHash: 'RXrzSgzbMh2FXnMJPwqL2UGeyIdbiks2G1oUvDS7fA8=', minFee: 1000 }, method: 'vote', methodArgs: [ '0x8944db7ce5abc02130dcc5bb96ee1c8a7c3a1ee8022b0bfb81b28581764b4695f60dfcaf9ffe2193f538c0df2d43e7b4a9f85a0f4cc12e4dd5d2df8bb0d1f034', '0xd50e00ddaa15a2f5181e46c3910100df4c5808230eef87df14d56ea5a7d40b4a468c5c656f3ec347a5344dc267df2aab6fdc92d711649fe692804c1614b98e47112b67866010c6ac1de6bcf26a51f609', '0x408f580000000000', '0x4097b00000000000', '0xea1f43d7', '0xcfde068196d23ec21e739eb94d1bb44de9243bd0747024d7d8ae730686b0d675', '0x334143574634484b50544755353535524b4646364b4554533536454f45424f344f534c34425453343658444848494850544e4f42593454525355', '0x3ff0000000000000', '0x49de27a17c0bf466f4bf7c2204905e60627c32a05d32c60f2bf82d73373904eccfde068196d23ec21e739eb94d1bb44de9243bd0747024d7d8ae730686b0d67500500063000000000000000000000000001101000000000000000600000000000000290000', '0x41cdcd6da4000000', '0x3ff0000000000000', '0x00' ], note: '', appID: 1009, sender: 'YHZYUAYUIYNXFMLK5WZ7PYGHVQUIEYULHAKGF5MCYSG76OYP2TYT2WQZRM', boxes: [ { appIndex: 1009, name: '0xd80562f0ea7ccd4ef7b1514be51272ef88e205dc7497c0ce5cf5c673a0ef9b5c' }, { appIndex: 1009, name: '0xa55bf54aa9d489c3395a844d7476efd08296875951191e1b96f35a3cd69a6981' } ], appAccounts: [], appForeignApps: [], appForeignAssets: [], lease: '0x49de27a17c0bf466f4bf7c2204905e60627c32a05d32c60f2bf82d73373904ec' }
2023-12-10T20:47:01.326Z INFO  Submitted 1000004424 vote(s) on request "JHPCPIL4BP2GN5F7PQRAJEC6MBRHYMVALUZMMDZL7AWXGNZZATWA"
```

If you see log messages with the `INFO` prefix, but none with `DEBUG`, then you
have not enabled debug logging and need to ensure that you have followed the
instructions in the beginning of this section properly. When running an observer
node with no stake, it is normal not to see messages after "Using seed...".

Issues with Gora customer applications often crop up at this stage. These are
most frequently caused by errors in Gora request encoding or data source
specification.

In case of incorrectly encoded request, the node will fail to decode the request
correctly and log an error message beginning with `Error parsing  request...`.
Make sure you are encoding the request ABI type properly, consulting examples in
[Developer Quick Start](https://github.com/GoraNetwork/developer-quick-start) if
necessary.

For problems with data sources, examine log messages after `Querying....`.
If there are no errors reported, check debug messages carefully to make sure that
data source URLs queried are correct, the content returned is valid and data
extraction expressions are matching it as intended. Currently nodes have
no way of explicitly reporting failures to customer smart contracts and will
simply return an empty result in most scenarios.

### Diagnosing issues with destination application

The last phase of processing where a Gora request can fail starts when node
voting concludes in consensus and a call is made to the destination smart
contract. This may happen because customer's destination app is either specified
incorrectly or fails during processing of Gora response.

The destination call is always initiated by just one Gora node. In multi-node
Gora networks, it is not possible to reliably predict which one it will be, so
one cannot rely on node logs in the this (most common) scenario. The recommended
way of debugging such issues is using [Developer Quick Start](https://github.com/GoraNetwork/developer-quick-start).
It provides a local development network with a single node, making the destination
call logs always available.

If your application is failing at this stage, examine the error folllowing
`Calling "voting#...` message in your local development node logs. An error
occuring inside your destination application will be reported in typical
Algorand smart contract error format. Bear in mind, that the destination call
is made in an inner transaction inside Gora voting smart contract and interpret
TEAL source context accordingly.

To mininize risks of making error in repsonse handling, we recommend using
Gora Python library available as a [PIP package](https://pypi.org/project/gora/ "Gora PIP package page").

## Base support

Gora supports [Base](https://base.org/) blockchain with Gora ERC-20 token
deployed on Base Sepolia and mainnet chains. Users can stake Gora tokens, make
Gora requests and receive responses. At the highest level, Gora workflow on
Base remains the same as on Algorand.

## Setting up a Gora node for Base

Gora CLI tool offers to enable Ethereum support during normal node installation
procedure (see [Getting Started](#getting-started)). The user chooses RPC
endpoints for Base access, then the CLI tool creates node accounts using these
automatically. Since only testnet networks are currently supported, official
free-tier endpoints are available and will be offered as defaults. When Gora is
deployed to mainnet networks, the user will have to provide mainnet endpoints
themselves, likely by using some of the paid services or running their own
nodes.

To check whether Base functionality is enabled, run `gora info`, e.g.:

```
$ gora info
...
EVM chain "baseMainnet":
  Server: "https://base-api.example.org"
  Address: "0x0779dFd62d85c6db566D71214BbD2F62A473C3e2"
$
```

This tells us that an EVM network named "baseMainnet" is enabled with
`https://base-api.example.org` as RPC API endpoint and`0x0779dFd62d85c6db566D71214BbD2F62A473C3e2`
as node address. Such information information is shown for each configured EVM
network.

#### Setting stake amount

For a Gora node to participate in consensus, it must have a valid stake.  At
this time, stakes on EVM networks can only be updated with Gora CLI tool using
`evm-set` command. Before stake can be increased, Gora tokens must be transferred
to the node's address using any Base-compatible wallet. Considering the example
above, it would be `0x0779dFd62d85c6db566D71214BbD2F62A473C3e2`.

Once node's token balance equals or exceeds the desired stake amount, run
`gora evm-set --network <network> stake <amount>` to make your stake on
`<network>` (e.g. "ethereumSepolia") to equal to `<amount>`. To reduce or
increase your stake relatively to current amount, prepend `+` or `-` sign to the
amount value. Unstaked tokens will be credited to the node's address.

#### Extra configuration details

The information below would not be necessary in most scenarios, but could be
useful for troubleshooting or re-configuration of EVM-enabled Gora nodes.

EVM blockchains are configured under `blockchain/evm` path of the Gora config.
For example, a freshly setup node can have the following under the above path
in its `~/.gora` file:

```
"evm": {
  "networks": {
    "ethereumSepolia": {
      "privKey": "0x16601d9647987f37f0472bb14bcd56c9085d1dcea4e1c999193c8b3e0a775472"
    },
    "baseSepolia": {
      "privKey": "0xc01c6a3dceb7b6de5a47b32e2866fbaa3c3c3cb1a5eba79ac11f7110b1a63891"
    }
  }
}
```

This only sets up private keys to node accounts on the configured networks.
When the node starts up, this configuration is merged with the default one built
into the GNR binary. In some cases, it may be necessary to override these
defaults - for example, to make the node use an alternative endpoint or another
version of Gora smart contract:

```
    "ethereumSepolia": {
      "privKey": "0x16601d9647987f37f0472bb14bcd56c9085d1dcea4e1c999193c8b3e0a775472",
      "server": "http://my-own-node.example.com:1234",
      "mainContract": "0x12345a8F9B261065D982DFB324D3292695B50d18"
    },
```