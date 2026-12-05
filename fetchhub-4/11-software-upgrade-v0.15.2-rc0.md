# Emergency software upgrade

This guide describes the procedure for **\*emergency\*** upgrade `fetchd v0.15.2-rc0`.

We kindly ask all validators and node operators to read through the following document carefully.

In case of questions or issues, feel free to reach me on Discord (`@v0id.ptr`), or Telegram [@v0idptr](https://t.me/v0idptr).

# About the upgrade

This is **emergency upgrade** incorporates fixes provided by Cosmos group for cosmos-sdk, cometbft, wasmvm and wamsd dependencies.
There is **\*no\*** governance proposal associated with this upgrade.

> :warning: This is **\*binary-only\*** release. At this moment, it is **\*not\*** possible to build the node binary from the source code - the only way how to upgrade is to use either the provided docker image, or the precompiled binaries attached to the [v0.15.2-rc0 release](https://github.com/fetchai/fetchd/releases/tag/v0.15.2-rc0).

The node binary is provided only as **\*static (musl) linux build\*** for `x86_64` & `aarch64` CPU architectures, and is available in 2 forms:

1. As publicly accessible docker image `fetchai/fetchd:v0.15.2-rc0-8c9efb4-musl` (it is a multi-platform image for both above mentioned CPU architectures)
2. As precompiled static binaries attached to the [v0.15.2-rc0 release](https://github.com/fetchai/fetchd/releases/tag/v0.15.2-rc0) (for both above mentioned CPU architectures)

The precompiled static binaries are exactly the same (= identical) as the binaries baked in the multi-platform docker images.



# Guide
This emergency upgrade is **strictly** halt-height based.
The chain halt is planned to happen exactly at the `30445927` block height, with estimated halt time on **Dec 5th 2026 at 12:05 UTC (24h format)** (`2026-12-05T12:05:00Z`).

## PREREQUISITE: Schedule the Chain Halt
⚠️The chain halt is **manual** and **must** be preconfigured manually ❗**BEFORE**❗ the halt block height `30445927` (ideally before Dec 5th 2026 at 11:00 UTC (24h format)) on each node by all validators and node operators using the following steps:

1. Gracefully stop your node
2. ⚠️Do **NOT** upgrade your binary at this stage
3. Define the halt height using one of the following 2 options depending on your need:
   * EITHER commandline switch: `fetchd` commandline add the `--halt-height 30445927` switch,
   * OR in the `config/app.toml` config file set `halt-height = 30445927` in the top-level scope
4. Start the node again using the ❗**\*OLD\*** `fetchd` binary (v0.15.1)❗,  and wait until the chain halt happens at the `30445927` block height.

## Upgrade itself

⚠️Wait until the node halts itself gracefully at the preconfigured block height `30445927`, then you can proceed with the upgrade.

Verify in the log, that the node has reached the preconfigured halt height `30445927`, and that it does not proceed with block processing anymore. 

❗If you see in the log, that nodes continues with processing new blocks beyond the `30445927` block height, then something is not right, and you should **\*NOT\*** proceed with the upgrade, but rather contact the validator community on Discord or Telegram.

> ⚠️If the node stopped processing new blocks at `30445927` height, but process didn't exit gracefully on it's onw, attempt manual stop - first try graceful stop by sending SIGTERM via `kill -15 <PID>`, and if that doesn't help kill it forcefully via `kill -9 <PID>`.

### Synchronise on Validators channel on Discord
Monitor the `validator-hub` channel on Discord what is happening with other validators.
In particular, how many validators actually halted at the predefined height and are ready to proceed further.

❗❗❗ Please do **\*NOT\*** progreress further with the upgrade unless validators will not reach the agreement on the discord channel, that the emergency upgrade is going ahead.

❗❗❗ Wait until the validators have reached a clear and unambiguous agreement in the `validator-hub` Discord channel. Proceed to the next steps **\*ONLY IF\*** such an agreement has been reached.

### Install new `fetchd` node binary

#### Option 1: Use the Docker image (highly recommended)
Please use the `fetchai/fetchd:v0.15.2-rc0-8c9efb4-musl` docker image from public Docker Hub image repository.
This is recommended route.

#### Option 2: Use the precompiled static binaries
Download the precompiled static binaries from the depending on your CPU architecture:
* `x86_64`:
  ```shell
    curl -LO https://github.com/fetchai/fetchd/releases/download/v0.15.2-rc0/fetchd_v0.15.2-rc0-8c9efb4_static_linux_x86_64.tgz
    ```
* `aarch64`:
  ```shell
    curl -LO https://github.com/fetchai/fetchd/releases/download/v0.15.2-rc0/fetchd_v0.15.2-rc0-8c9efb4_static_linux_aarch64.tgz
  ```
* sha256 checksums:
  ```shell
    curl -LO https://github.com/fetchai/fetchd/releases/download/v0.15.2-rc0/fetchd_v0.15.2-rc0-8c9efb4_static_linux.sha256.txt
  ```

Unpack the downloaded archive for your CPU architecture, which will produce the `fetchd` binary:
```shell
export ARCH=$(uname -m)
ARCH=$(uname -m)
tar -xzvf fetchd_v0.15.2-rc0-8c9efb4_static_linux_${ARCH}.tgz
```

> If you want, verify the checksum of the unpacked `fetchd` binary against the checksums published in the `fetchd_v0.15.2-rc0-8c9efb4_static_linux.sha256.txt` file.

Install the new binary by copying it in to a location where you need to have it for your deployment.

### Start the node with the new binary
⚠️ Verify version of new binary:
```shell
fetchd version
```
The output must print exactly the following version string:
```
v0.15.2-rc0-0-g8c9efb4
```

Make sure that the `--halt-height` cli switch will **\*NOT\*** be provided anymore at `fetchd` commandline, and the **\*revert\*** the `halt-height` setting in the `app.toml` config file back to `0` (`halt-height = 0`) or remove the setting from the conifg file.

👉 Start the node using the new `fetchd` binary (`v0.15.2-rc0`) and the same configuration you usually use to start the node.


⚠️ Monitor your node's logs, paying particular attention to whether the node has started successfully and whether it has resumed following the chain. This may take some time, but eventually chain consensus should resume, and the logs should show that the node is processing new blocks again.

⚠️ Please also monitor the validators channel on Discord to stay informed about the broader situation with the chain.
