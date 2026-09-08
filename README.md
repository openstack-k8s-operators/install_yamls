# k8s yaml generator/installer for Cloud Native OpenStack

The main purpose is to provide scripts to automate installing OpenStack in your *pre-installed* OpenShift environment.

Aside from generating Yaml and running *oc* commands to apply them to your cluster nothing in this repo should modify the local machine, require sudo, or make any changes to the local machine.

Helper scripts to automate installing CRC and required tools with versions used in openstack-k8s-operators can be found in [devsetup](devsetup/README.md).
These scripts/playbook require sudo permissions.

**Note**
The `install_yamls` project expects several dependencies on the host machine.
Without them the deployment will fail and you will have install them first.
In general terms, all tools required by Openshift are also required by `install_yamls`.
Most importanly, the `kubectl` must be present on the system.

## Secrets Management

All passwords and encryption keys are **dynamically generated** on first use
and cached in `.secrets.env` (gitignored). No hardcoded secrets are used.

| Command | Description |
|---|---|
| `make secrets` | Generate `.secrets.env` if it does not already exist |
| `make secrets_clean` | Delete `.secrets.env` so secrets are regenerated on next run |
| `make input` | Automatically runs `make secrets` before creating k8s secrets |

**Override a single field:** set it as an environment variable.
```bash
ADMIN_PASSWORD=custom_value make input
```

**Legacy override:** set `PASSWORD` to apply one value to all service password fields.
```bash
PASSWORD=shared_value make input
```

**Regenerate all secrets:**
```bash
make secrets_clean && make secrets
```

For scripts outside of make (e.g. `devsetup/ceph/deploy.sh`), export the
variables first:
```bash
eval "$(sed 's/ ?= /=/' .secrets.env | grep -v '^#')"
```

## Goals

1) WIP: Support installing individual operators for fast testing iteration

2) TODO: Support installing the combined Openstack umbrella operator

## Example using your preinstalled CRC (Code Ready Containers) Environment

Similar commands should work in any OCP environment though.
```bash
# set your CRC ENV variables and PATH for 'oc'
eval $(crc oc-env)

# one time operation to initialize PVs within the CRC VM
make crc_storage

# Install MariaDB Operator using OLM (defaults to quay.io/openstack-k8s-operators)
make mariadb MARIADB_IMG=quay.io/openstack-k8s-operators/mariadb-operator-index:latest

# Install Keystone Operator using OLM (defaults to quay.io/openstack-k8s-operators)
make keystone KEYSTONE_IMG=quay.io/openstack-k8s-operators/keystone-operator-index:latest
```

### Deploy example CRs
```bash
# Deploy MariaDB
make mariadb_deploy

# Deploy Keystone
make keystone_deploy
```

## Deploy dev env using CRC, edpm nodes with isolated networks

**Warning** The dev environment requires substantial resources to be deployed successfully. It is recommended that you deploy this environment on machines with enough overhead.

* clone install_yamls
```bash
git clone https://github.com/openstack-k8s-operators/install_yamls.git
```
* ensure the dependencies are installed
```bash
cd install_yamls/devsetup
make download_tools
```

* install CRC
```bash
cd install_yamls/devsetup
CPUS=12 MEMORY=25600 DISK=100 make crc
```

* login to OCP (the kubeadmin password is auto-generated in `.secrets.env`)
```bash
eval $(crc oc-env)
oc login -u kubeadmin -p $(grep KUBEADMIN_PWD ../.secrets.env | sed 's/.*?= *//' ) https://api.crc.testing:6443
```

* attach libvirt default network to the crc (default IP 192.168.122.10). This network is used as a vlan trunk to isolate the networks using vlans.
```bash
make crc_attach_default_interface
```

* create edpm nodes
```bash
EDPM_TOTAL_NODES=2 make edpm_compute
```

* create dependencies (secrets are auto-generated on first `make input`)
```bash
cd ..
make crc_storage
make input
```

* install openstack-operator either from quay.io or the redhat-marketplace

install using the latest openstack-operator-index from quay.io
```bash
make openstack
```
install using the redhat-marketplace
```bash
REDHAT_OPERATORS=true make openstack
```

* create the initialization resource (this deploys the operators)
```bash
make openstack_init
```

**Note** this will also run the openstack_prep target, which if NETWORK_ISOLATION == true will install nmstate and metallb operator, configure the secondary interface of the crc VM via nncp, creates the network-attachment-definitions for datacentre, internalapi, storage and tenant network. Also the metallb l2advertisement and the ipaddresspools get created.

The following NADs with ip ranges get configured:
```
internalapi: 172.17.0.30-172.17.0.70
storage:     172.18.0.30-172.18.0.70
tenant:      172.19.0.30-172.19.0.70
```

The following IPAddressPools with ip ranges get configured:
```
internalapi: 172.17.0.80-172.17.0.90
storage:     172.18.0.80-172.18.0.90
tenant:      172.19.0.80-172.19.0.90
```

* (optional) Use fresh s2i images to get opendev/master content for the
  OpenStack services:
```bash
make openstack_versions_master
```
This fetches the current `master-latest` image digests and creates the
`OpenStackVersion` CR. Run it after `make openstack` (so the CRDs exist) and
before `make openstack_deploy`; `OPENSTACK_VERSION_NAME` must match the name of
the `OpenStackControlPlane` you are about to deploy (it defaults to
`openstack-galera-network-isolation`). Catalog tags pin specific image SHAs, so
re-running this target is how you roll forward to newer upstream builds without
deploying a new catalog version.

* (optional) deploy ceph container using storage network
```bash
HOSTNETWORK=false NETWORKS_ANNOTATION=\'[\{\"name\":\"storage\",\"namespace\":\"openstack\"\}]\' MON_IP=172.18.0.30 make ceph TIMEOUT=90
```

**Note** as it is the first pod requesting an ip using the storage network, it will get the first IP from the configured range in the whereabouts ipam pool, which is 172.18.0.30 .

* deploy the ctlplane

If `NETWORK_ISOLATION == true`, `config/samples/core_v1beta1_openstackcontrolplane_network_isolation.yaml` will be used, if `false` then `config/samples/core_v1beta1_openstackcontrolplane.yaml`.

```bash
make openstack_deploy
```

(optional) To deploy with ceph as backend for glance and cinder, a sample config can be found at https://github.com/openstack-k8s-operators/openstack-operator/blob/main/config/samples/core_v1beta1_openstackcontrolplane_network_isolation_ceph.yaml .

**Note** Make sure to replace the `_FSID_` in the sample with the one from the ceph cluster. When deployed with `make ceph`

```bash
curl -o /tmp/core_v1beta1_openstackcontrolplane_network_isolation_ceph.yaml https://raw.githubusercontent.com/openstack-k8s-operators/openstack-operator/main/config/samples/core_v1beta1_openstackcontrolplane_network_isolation_ceph.yaml
FSID=$(oc get secret ceph-conf-files -o json | jq -r '.data."ceph.conf"' | base64 -d | grep fsid | sed -e 's/fsid = //') && echo $FSID
sed -i "s/_FSID_/${FSID}/" /tmp/core_v1beta1_openstackcontrolplane_network_isolation_ceph.yaml
oc apply -f /tmp/core_v1beta1_openstackcontrolplane_network_isolation_ceph.yaml
```

Wait for the ctlplane to be up.

At this point the ctlplane is deployed with the services using isolated networks as specified in the CR sample.

**Note** Deployment may take longer than the default timeout allows for. In these cases, make sure to adjust `DATAPLANE_TIMEOUT` variable.

* deploy edpm compute
```bash
# To use a NTP server other than the ntp.pool.org default one, override the DATAPLANE_NTP_SERVER variable
DATAPLANE_TOTAL_NODES=2 make edpm_wait_deploy
```
Note: if you used the `edpm_deploy` target to start the deployment then after
the compute services are visible in `openstack compute service list` you need
to manually run host discovery:
```bash
make edpm_nova_discover_hosts
```

* wait until finished, then can check the env
```bash
oc -n openstack rsh openstackclient
openstack compute service list
```
Producing a list of services:
```
+--------------------------------------+----------------+------------------------+----------+---------+-------+----------------------------+
| ID                                   | Binary         | Host                   | Zone     | Status  | State | Updated At                 |
+--------------------------------------+----------------+------------------------+----------+---------+-------+----------------------------+
| f464521e-19d0-4b2d-9cdb-92aa17c677c9 | nova-conductor | nova-cell0-conductor-0 | internal | enabled | up    | 2023-04-11T17:36:27.000000 |
| bdec6195-e9e0-463c-a64a-0ab0bc5238af | nova-scheduler | nova-scheduler-0       | internal | enabled | up    | 2023-04-11T17:36:19.000000 |
| e8a6d8d1-8a56-490c-8adb-19ec8b1fb8c9 | nova-conductor | nova-cell1-conductor-0 | internal | enabled | up    | 2023-04-11T17:36:27.000000 |
| 2833213e-7ba7-4fc2-a5b6-3467f04368e4 | nova-compute   | edpm-compute-1         | nova     | enabled | up    | 2023-04-11T17:36:23.000000 |
| bafb827c-6380-408d-afea-2cc2167b3916 | nova-compute   | edpm-compute-0         | nova     | enabled | up    | 2023-04-11T17:36:23.000000 |
+--------------------------------------+----------------+------------------------+----------+---------+-------+----------------------------+
```

```bash
openstack network agent list
```

Producing a list of agents.
```
+--------------------------------------+------------------------------+--------------------+-------------------+-------+-------+----------------------------+
| ID                                   | Agent Type                   | Host               | Availability Zone | Alive | State | Binary                     |
+--------------------------------------+------------------------------+--------------------+-------------------+-------+-------+----------------------------+
| 74bdefce-79df-4d0a-8bb4-1fe7cb6b0af5 | OVN Controller agent         | crc-9ltqk-master-0 |                   | :-)   | UP    | ovn-controller             |
| b319f055-d7da-4fb3-92f2-ea30e82b7452 | OVN Controller Gateway agent | edpm-compute-0     |                   | :-)   | UP    | ovn-controller             |
| 2fe19901-a7ee-4820-a43f-f5d32a303165 | OVN Controller Gateway agent | edpm-compute-1     |                   | :-)   | UP    | ovn-controller             |
| 24ac30d9-35ce-5c0e-a6b1-7cb098c4ecbf | OVN Metadata agent           | edpm-compute-1     |                   | :-)   | UP    | neutron-ovn-metadata-agent |
| 9d5bdc6f-225e-5309-8e82-c43b839996cc | OVN Metadata agent           | edpm-compute-0     |                   | :-)   | UP    | neutron-ovn-metadata-agent |
+--------------------------------------+------------------------------+--------------------+-------------------+-------+-------+----------------------------+
```

## Simple steps to validate the deployment

```
cd devsetup
make edpm_deploy_instance
```

## Deployment on OKD distro

To deploy operators in okd community distro add parameter OKD=true to the make commands.

```bash
make openstack OKD=true
```

## Disconnected environment testing

**Note**: This tests OpenStack operators/images in disconnected mode using the internal registry as a mirror, not a fully disconnected OCP cluster.

To test OpenStack deployment in a disconnected environment using the OpenShift internal registry as a mirror:

```bash
# Install required tools (includes oc-mirror)
cd devsetup && make download_tools && cd ..

# Setup storage first
make crc_storage

# Setup mirror registry - mirrors operator index and all related images using oc-mirror v2
# This also configures the registry as insecure if no CA is set up
make mirror_registry

# Run make openstack using the command output by mirror_registry
make openstack OPENSTACK_IMG=<mirrored-catalog-url>

# Continue with the usual deployment workflow
make openstack_deploy
make edpm_deploy
```

Two mirroring modes are available:

| Target | Mode | Description |
|--------|------|-------------|
| `make mirror_registry` | Insecure | Configures registry as insecure (skips TLS verification) |
| `make mirror_registry_secure` | Secure | Sets up CA trust first, then mirrors with TLS verification |

Both targets use `oc-mirror v2` to mirror the operator catalog and all related images.

**Features:**
- Uses `--max-nested-paths 2` to work with internal registry path limitations
- Replaces `registry.redhat.io` images with `quay.io` equivalents (no auth required)
- Generates and applies IDMS/ITMS for image redirection
- Sets `mirrorSourcePolicy: NeverContactSource` on all IDMS entries to block source registries (true disconnected testing)

For secure mode (testing operator CA bundle support):
```bash
make mirror_registry_secure
```

Cleanup:
```bash
make mirror_registry_cleanup
```

**Tool requirements:**
- `oc-mirror`: Install via `cd devsetup && make download_tools` (or `make download_tools DOWNLOAD_TOOLS_SELECTION=oc_mirror`)
- `skopeo`: For digest inspection (installed via `make download_tools`)

## OpenStack Lightspeed

### Deploying OpenStack Lightspeed

You can use `make openstack_lightspeed` to deploy the `lightspeed-operator` and then create a Lightspeed CR
to deploy the Lightspeed service.

```yaml
apiVersion: lightspeed.openstack.org/v1beta1
kind: OpenStackLightspeed
metadata:
  name: openstack-lightspeed
  namespace: openstack-lightspeed
spec:
  defaultModel: my-model
  models:
    - name: my-model
      llmEndpoint: https://your-llm-endpoint-url/v1
      llmEndpointType: openai
      modelName: gemini-3.5-flash
      llmCredentials: openstack-lightspeed-secret
  tlsCACertBundle: openstack-lightspeed-cert
```

Edit the CR as appropriate and save it as `cr.yaml`. You also need to get your LLM API token and save it in `apitoken.yaml`.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: openstack-lightspeed-secret
  namespace: openstack-lightspeed
type: Opaque
stringData:
  apitoken: your-secret-token
```

Some LLM endpoints require a TLS server certificate. If it is your case, save it in `cert.yaml`. If not, remove
the `tlsCACertBundle` field from `cr.yaml`.

```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: openstack-lightspeed-cert
  namespace: openstack-lightspeed
data:
  cert.crt: |
    -----BEGIN CERTIFICATE-----
    -----END CERTIFICATE-----
```

Running the following commands will deploy the operator and the service.

```bash
make openstack_lightspeed
oc apply -f apitoken.yaml
oc apply -f cert.yaml # if you need the certificate
oc apply -f cr.yaml
```

### Removing OpenStack Lightspeed

You can remove the Lightspeed service and the operator by running:

```bash
oc delete -f cr.yaml
oc delete -f apitoken.yaml
oc delete -f cert.yaml # if you applied this too
make openstack_lightspeed_cleanup
```
