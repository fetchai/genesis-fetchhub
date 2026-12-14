# Software upgrade

This guide describes the procedure for the regular software upgrade to `fetchd v0.15.2`, following the emergency upgrade `v0.15.2-rc0`.

The upgrade is scheduled to take place at the preconfigured block halt height `30579097` (estimated halt time: `2026-12-14T11:00:00Z`).

For details, see the [Governance Proposal #43: Post-emergency Maintenance Upgrade](https://www.mintscan.io/fetchai/proposals/43).

# About the upgrade

The main goal of this regular software upgrade is to switch from private dependencies to public ones, replacing the private dependencies used during the emergency upgrade.


# Pre-requisites

## Set environment variables

We suggest setting the following environment variable, since it is used in commands below:

> :warning: If you need to use quotes `"..."` in a value of the environment variable below **\*and\*** at the same time the `~` tilde expansion variable, please do **\*not\*** include the tilde expansion character inside quotes.

```shell
export FETCHD_HOME_DIR=~/.fetchd
```

# Upgrade procedure

## Chain halt

Wait until the blockchain reaches the target upgrade block height `30579097` defined in the governance proposal [Governance Proposal #43: Post-emergency Maintenance Upgrade](https://www.mintscan.io/fetchai/proposals/43).
At that point, all nodes will halt.
It is **\*expected\*** to see an upgrade-required error in the logs similar to:

```log
ERR UPGRADE "v0.15.2" NEEDED at height: 30579097
ERR CONSENSUS FAILURE!!! err="UPGRADE \"v0.15.2\" NEEDED at height: 30579097"
```

Once this happens, node operators can proceed with installation of the new `v0.15.2` version of the `fetchd` executable.

## Install new fetchd version

You can either use the Docker image prepared for this release (recommended), or build the `fetchd` executable locally.

### Docker image
> We recommend this option, since it makes sure that the node binary is exactly the same for everyone who chooses this option.

Please use `fetchai/fetchd:v0.15.2-c973f0c-musl` docker image publicly accessible on Docker Hub image repository.

It is a multi-platform image for `x86_64` & `aarch64` CPU architectures, containing **\*static (musl) linux build\*** of `fetchd` binary.

### Local build

You need to use `go` lang version `1.26.0` or higher.
Our docker build uses `golang:1.26.11` image, so you can use the same image to build the binary locally.

You may already have the `fetchd` repository on your machine from the previous installation. If not, you can clone it as follows:

```bash
git clone --branch v0.15.2 https://github.com/fetchai/fetchd fetchd_v0.15.2
cd fetchd_v0.15.2
```

If you already have an existing clone, place yourself in the repository and run:

```bash
git fetch
git clean -fd
git checkout v0.15.2
```

Now install the new `fetchd` version.

You can choose from dynamically or statically linked builds.
The statically linked build is recommended, since it is more portable and does not depend on the libraries installed on your machine.

* **EITHER** **\*dynamically\*** linked build:
   ```bash
   make install
   ```

* **OR** **\*statically\*** linked build:
   ```bash
   make install-static
   ```

Verify the version of the `fetchd` executable:
```shell
fetchd version
```
It **\*must\*** print:
```shell
v0.15.2-0-gc973f0c
```
Make sure the version is correct before proceeding further.


## Backup your node (**\*not\*** mandatory, but recommended)

A backup is not mandatory, though if something goes sideways, it gives operators the ability to revert to the state at which the mainnet halted.

> Commands below **\*require\*** the `FETCHD_HOME_DIR` environment variable to be set. See [Set environment variables](#set-environment-variables).

:exclamation: Before doing this step, consider the amount of data in the node home directory, since backup may take a considerable amount of time and disk space.

Run the following command to determine the amount of data stored by the node:

```shell
du -sh $FETCHD_HOME_DIR
```

If you decide to proceed with a backup, use:

```shell
tar cf $FETCHD_HOME_DIR/node_backup.tar -C $FETCHD_HOME_DIR --exclude=wasm/wasm/cache config data wasm
```

# Execute upgrade procedure steps

## Confirm fetchd version

Confirm the version of the `fetchd` executable:

```shell
fetchd version
```

It **\*must\*** print:
```shell
v0.15.2-0-gc973f0c
```

## Execute the actual upgrade

Start the **\*NEW\*** version (`v0.15.2`) of the `fetchd` node using the setup/configuration you usually use to start the node.

If your node home directory is default (`~/.fetchd`), run:

```shell
fetchd start
```

If your node uses a custom home directory, run for example:

```shell
fetchd --home $FETCHD_HOME_DIR start
```

# Expected upgrade logs

After startup, the node will begin the migration process. The exact upgrade name and block height shown in the logs will correspond to the governance proposal, but the upgrade output is expected to include the following kinds of entries:

```log
INF starting node with ABCI CometBFT in-process module=server
INF ABCI Handshake App Info ... software-version=v0.15.2
INF applying upgrade "v0.15.2..." at height: 30579097 module=x/upgrade
```

Once the upgrade is done, logs similar to the following one should appear:
```log
INF finalized block ... height=30579097 module=consensus ...
INF executed block ... height=30579097 module=consensus
INF committed state ... height=30579097 module=consensus
INF Completed ABCI Handshake - CometBFT and App are synced ...
INF Version info ... tendermint_version=0.38.27
```

After this point, the node waits until enough validators have upgraded and rejoined the network, with at least 2/3 of the global stake online. Once that threshold is reached, mainnet consensus resumes block generation automatically, and the network upgrade procedure is finished from the conceptual standpoint.
