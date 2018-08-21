# SDK Demo Walkthrough

We use a pre-installed VirtualBox VM for this demo. You find instructions for the demo setup at the end of this document.

## Walkthrough

### Step 0.: Preparations

Login: `tango`/`tango`

Activate virtual env:
```bash
source venv-tng-sdk/bin/activate
```

### Tango workspace

* Start demo by initializing a Tango workspace at `~/.tng-workspace`: 

  ```bash
  tng-workspace
  ```

  As this only has to be done once, it'll show `A workspace already exists in /home/tango/.tng-workspace. Please specify a different location.`.

### Descriptor generator GUI

**TODO:** Replace by local descriptorgen running offline (see [issue](https://github.com/sonata-nfv/tng-sdk-descriptorgen/issues/46)).

* Open https://sonata-nfv.github.io/tng-sdk-descriptorgen/ inside a browser (should be bookmarked)
* Change description: "NS for year 1 demo"
* Add VNFs:
  * haproxy-vnf
  * squid-vnf
* Generate and show descriptors
* As an example, edit the resource requirements of the HA proxy:
  * Set memory to 4 GB
  * Set storage to 30 GB
* Download and unzip it

### Project project

* Show project status: 

  ```bash
  tng-project -p descriptors --status
  ```
* Add License file (or any other file, eg, logo or holiday photo :D):

  ```bash
  cp LICENSE.txt descriptors/LICENSE.txt
  tng-project -p descriptors --add descriptors/LICENSE.txt
  tng-project -p descriptors --status
  ```

* Now change to using `squid-haproxy` instead of the downloaded `descriptors` folder:

  * Explain that the generated descriptors were manually extended to define the service specifics (manual modification skipped in the demo); organized into folders; logo etc was added

* Show project status: 

  ```bash
  tng-project -p squid-haproxy --status
  ```
  Now shows some more files. **TODO:** What to do with the generated OSM descriptors? Simply add to the `squid-haproxy` project?

### Project validation

**TODO:** Use validation GUI once available. Until then prepare with validation CLI.

**TODO:** Does the validation tool expect the VNFDs to be in a separate directory specified by `dpath` below?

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