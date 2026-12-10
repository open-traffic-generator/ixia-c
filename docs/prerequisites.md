# Ixia-c Prerequisites

## System Prerequisites

### CPU and RAM

The minimum memory and cpu requirements for a basic use-case are as follows:

* `keng-controller`: Each instance requires at least 10m CPU core and 25Mi RAM.
* `ixia-c-traffic-engine`: Each instance requires 200m CPU core per test port, plus one shared CPU core and 60Mi RAM. Generic formula for CPU cores is `1 + 2 * number_of_ports`.
* `ixia-c-protocol-engine`: Each instance requires 200m CPU core and 350Mi RAM per port.

For more granularity on resource requirements for advanced deployments, see [Resource requirements](reference/resource-requirements.md).

### OS and Software

* x86_64 Linux Distribution (Centos 7+ or Ubuntu 18+ have been tested)
* Docker 19+ (as distributed by <https://docs.docker.com/>)
* For test-environment,
    * Python 3.10 to 3.12 (with `pip`), as supported by `snappi`, or
    * Go 1.26+ (required by `gosnappi` v1.62.0 and later)
* ARM64 (aarch64) hosts are supported for standalone Docker deployments of `keng-controller` and `ixia-c-traffic-engine`, using the `-arm64` image variants listed in the [release notes](releases.md). This is not supported in KNE environments.

> Python 3.6 and 3.7 are no longer supported, as `grpcio` could not be upgraded to a version that supports them.

### Hosts with many vCPUs

When `ixia-c-traffic-engine` is started with `OPT_NO_PINNING` enabled, hosts with more than 128 vCPUs are supported from release v1.65.0-1 onwards (verified up to 224 vCPUs). Earlier releases crash on startup with `EAL: invalid parameter for --lcores`.

## Hardware Prerequisites

These apply only when using Ixia Chassis & Appliances (Novus, AresOne) or UHD400 as the test ports.

### Ixia Chassis & Appliances (Novus, AresOne)

* IxOS installed on the chassis must be compatible with `keng-layer23-hw-server`:
    * IxOS versions earlier than `10.80.EA` are deprecated. `set_config` returns a warning for ports on such chassis, and support will be discontinued in a future release (not before June 30, 2026). Upgrade to `10.80.EA` or later is strongly recommended.
    * IxOS up to `26.6.x` is supported without warnings.
* If the `keng-layer23-hw-server` version is upgraded or downgraded, reboot the ports used from this container once before running tests.
* MACsec testing is supported only on the AresOne-P load module and requires IxOS `26.1.2605.1 0.HF002490` (a hot fix build over IxOS `26.1.EA`) on the chassis. To view decrypted packets, use the Keysight specific Wireshark build.

### UHD400

* UHD400 artifacts version `1.5.10` or the version listed in the build details of the [release notes](releases.md) for the release being used.

## Software Prerequisites

### Docker

* Docker Engine (Community Edition)

### Python

* **Ensure that you have `python` and `pip` installed on your system.**

    You may have to use `python3` or `absolute path to python executable` depending on the Python Installation on your system.

    ```sh
    python -m pip --help
    ```

    If you do not see a help message, see [pip installation guide](https://pip.pypa.io/en/stable/installing/), .

  * **It is recommended that you use a python virtual environment for development.**

    ```sh
    python -m pip install --upgrade virtualenv
    # create virtual environment inside `env/` and activate it.
    python -m virtualenv env
    # on linux
    source env/bin/activate
    # on windows
    env\Scripts\activate on Windows
    ```

> If you do not want to activate the virtual env, use `env/bin/python` (or `env\scripts\python` on Windows) instead of `python`.

## Network Interface Prerequisites

In order for `ixia-c-traffic-engine` to function, several settings need to be tuned on the host system. They are as follows:

1. Ensure that all the existing network interfaces are `Up` and have `Promiscuous` mode enabled.

* The following example illustrates a sample configured interface `eth1`

    ```sh
    # check interface details
    ip addr
    # configure as required
    ip link set eth1 up
    ip link set eth1 promisc on
    ```

2. (Optional) You need to create the `veth` interface pairs, to deploy the `ixia-c-traffic-engine` against them.

    ```sh
    # create veth pair veth1 and veth2
    ip link add veth1 type veth peer name veth2
    ip link set veth1 up
    ip link set veth2 up
    ```
