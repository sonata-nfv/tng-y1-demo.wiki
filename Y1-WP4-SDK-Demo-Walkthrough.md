# SDK Demo Walkthrough

This page documents the 5GTANGO Y1 Review Demo of WP4 (SDK).

We use a pre-installed VirtualBox VM for this demo. You find instructions for the demo setup at the end of this document. We cannot make the VM public due to login credentials stored in it. Ask Manuel (UPB) if you need details.

## Playbook

The actual demo: step-by-step.

### Step 0: Preparations

Login: `tango`/`tango`

Activate VPN tunnel to Athens testbed:
```bash
# in ~/ (keep terminal open)
sudo ./vpn_to_athens.sh

# check connectivity
curl http://sta-vnv-ath-v4-0.5gtango.eu
```

Activate virtual env:
```bash
source venv-tng-sdk/bin/activate
```

Start tng-sdk-validate GUI:
```bash
cd ~/tng-sdk-validation/src/tngsdk/validation/gui
# start (leave terminal open)
./entrypoint.sh
# stop (ctrl+c)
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

#### CLI

Default:
```bash
# syntax: yes / integrity: yes / topology: yes / custom: no
tng-sdk-validate --project squid-haproxy/ -t
```

Custom rules:
```bash
# syntax: yes / integrity: yes / topology: yes / custom: yes
tng-sdk-validate --project squid-haproxy/ -c --cfile ../sdk/validation/rule1.yml 
```

#### GUI

1. Browse: http://127.0.0.1:8080/
1. Check: [X] _Syntax_ [X] _Integrity_ [X] _Topology_
1. Fill _Descriptor Path_: `/home/tango/tng-y1-demo/tango/squid-haproxy`
1. Hit: _Validate_
1. Scroll up in _New Validation_ window to see list of validations
1. Click _View_


### Step 6: Packaging

```bash
# create the package
tng-package -p squid-haproxy/

# show the package contents
engrampa eu.5gtango.ns-squid-haproxy.0.1.tgo

# (optionally) unpackage the package
tng-package -u eu.5gtango.ns-squid-haproxy.0.1.tgo -o example
```

### Step 7: On-board the package to 5GTANGO V&V

Helper scripts for on-boarding can be found in `~/bin`.

```bash
tng-onboard https://sta-vnv-ath-v4-0.5gtango.eu eu.5gtango.ns-squid-haproxy.0.1.tgo
```

Show on-boarded packages:

* 5GTANGO Portal: https://sta-vnv-ath-v4-0.5gtango.eu

### Step 8 (optional): On-board the package to an OSM v4.0 installation

The used OSM installation will only show the on-boarding process. We will NOT instantiate on OSM.

Prepare OSM platform: [see here](https://github.com/sonata-nfv/tng-y1-demo/wiki/Y1-WP4-SDK-Demo-Walkthrough#prepare-the-osm-machine)

```bash
tng-onboard-osm http://fgcn-osm1.cs.upb.de eu.5gtango.ns-squid-haproxy.0.1.tgo
```

Show on-boarded packages:

* OSM GUI: http://fgcn-osm1.cs.upb.de/

- **TODO**: Have a single service project/package for both platforms (currently the command points to an specialized package)
- **TODO**: Check possible issues with UPB firewall to access OSM machine remotely


### Step X: THE END

That's it.

---


# Additional Information

Additional information for preparation and installation.

## Bugs to be introduced before demo

The following bugs can be introduced into the prepared demo project prior a demo run. They are then detected in the validation step and can be fixed live!

NSD: `squid-haproxy/Definitions/ns-squid-haproxy.yaml`
```yaml
### BUG 1 (syntax)
vendorr: "eu.5gtango"  # BUG: 'vendorr' should be 'vendor'
name: "ns-squid-haproxy"
version: "0.1"
author: "Luis Hens"
description: "Ns for year 1 demo"

### BUG 2 (integrity)
network_functions:
  - vnf_id: "vnf_squid"
    vnf_vendor: "de.5gtango"  # BUG: 'de' should be 'eu'
    vnf_name: "squid-vnf"
    vnf_version: "0.2"

### BUG 3 (topology)
virtual_links:
  - id: "mgmt"
    connectivity_type: "E-LAN"
    connection_points_reference:
      - "vnf_squid:cpmgmtt"  # BUG 'cpmgmtt' should be 'cpmgmtt'
      - "vnf_haproxy:cpmgmt"      
      - "mgmt"
```

VNFD: `squid-haproxy/Definitions/haproxy_vnf.yaml`
```yaml
### BUG 4 (custom rule)
resource_requirements:
      cpu:
        vcpus: 1
      memory:
        size: 4   # BUG: use 3 instead of 4
        size_unit: "GB"
```


## Setup

* Clone and install inside virtual environment
  * [`tng-sdk-project`](https://github.com/sonata-nfv/tng-sdk-project)
  * [`tng-sdk-validation`](https://github.com/sonata-nfv/tng-sdk-validation)
      * GUI installation is documented [here](https://github.com/sonata-nfv/tng-sdk-validation/tree/master/src/tngsdk/validation/gui)
      * `npm webpack` should be done as second command 
      * Firefox needs addon: https://addons.mozilla.org/en-US/firefox/addon/access-control-allow-origin/
  * [`tng-sdk-package`](https://github.com/sonata-nfv/tng-sdk-package)
* Clone
  * `tng-sdk-descriptorgen`
  * `tng-y1-demo`
* Remove any files in the Downloads folder from previous runs except `LICENSE`

## Target Environment

Description of the target environments, e.g., the 5GTANGO SP to on-board the final service at the end of this demo.

### 5GTANGO

* SP for demo: https://sta-sp-ath-v4-0.5gtango.eu
* VnV for demo: https://sta-vnv-ath-v4-0.5gtango.eu


#### List Packages

```
curl -k https://sta-vnv-ath-v4-0.5gtango.eu/api/v3/packages/
```

#### Delete Packages

```
curl -k -X DELETE https://sta-vnv-ath-v4-0.5gtango.eu/api/v3/packages/ {UUDI}
```


### OSM

* Target: fgcn-osm1.cs.upb.de
* GUI: http://fgcn-osm1.cs.upb.de/

#### Prepare the OSM machine

Configurations are done in `.profile`

1. `screen`
1. `cd tng-sdk-package`
1. `source venv/bin/activate`
1. `tng-pkg -s -v`