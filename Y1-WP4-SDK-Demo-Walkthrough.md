# SDK Demo Walkthrough

We use a pre-installed VirtualBox VM for this demo. You find instructions for the demo setup at the end of this document.

## Walkthrough

### Step 0: Preparations

Login: `tango`/`tango`

Activate virtual env:
```bash
source venv-tng-sdk/bin/activate
```

### Step 1: Initialize 5GTANGO SDK workspace

```bash
tng-workspace
```

This create a new workspace at: `~/.tng-workspace`.

As this only has to be done once, it'll show `A workspace already exists in /home/tango/.tng-workspace. Please specify a different location.`.

### Step 2: Initial descriptor/project generation

**TODO:** Replace by local descriptorgen running offline (see [issue](https://github.com/sonata-nfv/tng-sdk-descriptorgen/issues/46)).

* Browser: https://sonata-nfv.github.io/tng-sdk-descriptorgen/
* Change description: "NS for year 1 demo"
* Add VNFs:
  * haproxy-vnf
  * squid-vnf
* Generate and show descriptors
* Download and unzip it (create new folder `Downloads/squid-haproxy` during unzipping)

### Step 3: Use tng-project to add files to new project

```bash
cd ~/Downloads
# show project status
tng-project -p squid-haproxy --status

# add License file to project:
cp LICENSE squid-haproxy/LICENSE
tng-project -p squid-haproxy --add squid-haproxy/LICENSE
tng-project -p squid-haproxy --status
```

### Step 4: Switch to prepared `squid-haproxy` project

```bash
cd ~/tng-y1-demo/tango/
# show project status
tng-project -p squid-haproxy --status
# show project structure
tree squid-haproxy
# show descriptors
subl squid-haproxy
```

Show and explain the structure of our descriptors.


### Step 5: Local project validation

TODO

* Validate project syntax:

  ```bash
  tng-sdk-validate --project squid-haproxy --workspace ~/.tng-workspace -s
  ```

  Alternative:
  * Validate correctness of VNFDs:

    ```bash
    tng-sdk-validate --function path/to/project/source/vnfd/vnfd1.yml
    ```

  * Validate correctness of NSD:

    ```bash
    tng-sdk-validate --service path/to/project/source/nsd/nsd.yml --dpath path/to/project/source/vnfd/ --dext yml -t
    ```

* This will throw an error because the NSD name isn't in all lowercase letters (violation of schema): `2018-08-13 16:53:31 [ERROR][validator.events] Invalid syntax in service 'eu.5gtango.NS-squid-haproxy.0.1': 'NS-squid-haproxy' does not match '^[a-z0-9\\-_.]+$'`

  * Update the NSD by setting the name to `ns-squid-haproxy` instead
  * Rerun the validation; now there should be no more errors

### Packaging

* Package the final project:

  ```bash
  tng-package -p squid-haproxy
  ```

### Upload to V&V

As a transition to the V&V demo

**TODO**

### IDEA: On-board to SP and OSM as IEEE NFV-SDN

* but don't instantiate on OSM.
TODO: We need OSM descriptors if we want to onboard to OSM!

## Setup

* Clone and install inside virtual environment
  * [`tng-sdk-project`](https://github.com/sonata-nfv/tng-sdk-project)
  * [`tng-sdk-validation`](https://github.com/sonata-nfv/tng-sdk-validation)
  * [`tng-sdk-package`](https://github.com/sonata-nfv/tng-sdk-package)
* Clone
  * `tng-sdk-descriptorgen`
  * `tng-y1-demo`
* Remove any files in the Downloads folder from previous runs except `LICENSE.txt`
* Copy the prepared project from `~/tng-y1-demo/sdk/squid-haproxy` to `~/Downloads/squid-haproxy`. This project should be consistent with the one used in the V&V ([this one?](https://github.com/sonata-nfv/tng-y1-demo/tree/master/tango/squid-haproxy))