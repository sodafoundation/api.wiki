## 1. How to install an opensds local cluster
### Pre-config (Ubuntu 16.04)
All the installation work is tested on `Ubuntu 16.04`, please make sure you have installed the right one. Also `root` user is REQUIRED before the installation work starts.

* packages

Install following packages:
```bash
apt-get update && apt-get install -y git make curl wget libltdl7 libseccomp2 libffi-dev gawk
```
* docker

Install docker:
```bash
wget https://download.docker.com/linux/ubuntu/dists/xenial/pool/stable/amd64/docker-ce_18.06.1~ce~3-0~ubuntu_amd64.deb
dpkg -i docker-ce_18.06.1~ce~3-0~ubuntu_amd64.deb
```
Install docker-compose:
```bash
curl -L "https://github.com/docker/compose/releases/download/1.23.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```
* golang

Check golang version information (v1.12.x):
```bash
root@proxy:~# go version
go version go1.12.1 linux/amd64
```
You can install golang by executing commands below:
```bash
wget https://storage.googleapis.com/golang/go1.12.1.linux-amd64.tar.gz
tar -C /usr/local -xzf go1.12.1.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' >> /etc/profile
echo 'export GOPATH=$HOME/gopath' >> /etc/profile
source /etc/profile
```

### Download opensds-installer code
```bash
git clone https://github.com/opensds/opensds-installer.git
cd opensds-installer/ansible
# Checkout the latest stable release. Current stable release: stable/capri. If you want to get the master branch of all components, you can skip this step. (Attn: Master may not be stable or tested fully)
git checkout stable/capri
```

### Install ansible tool
To install ansible, run the commands below:
```bash
# This step is needed to upgrade ansible to version 2.4.2 which is required for the "include_tasks" ansible command.
chmod +x ./install_ansible.sh && ./install_ansible.sh
ansible --version # Ansible version 2.4.x is required.
```

### Configure opensds install variables:
##### System environment:
Firstly you need to modify `host_ip` in `group_vars/common.yml`, and you can specify which project (hotpot or gelato) to be deployed:
```yaml
# This field indicates local machine host ip
host_ip: 127.0.0.1

# This field indicates which project should be deploy
# 'hotpot', 'gelato' or 'all'
deploy_project: all
```

If you want to integrate OpenSDS with k8s csi, please modify `nbp_plugin_type` to `csi` in `group_vars/sushi.yml`:
```yaml
# 'hotpot_only' is the default integration way, but you can change it to 'csi'
# or 'flexvolume'
nbp_plugin_type: hotpot_only
```

##### LVM
If `lvm` is chosen as storage backend, modify `group_vars/osdsdock.yml`:
```yaml
enabled_backends: lvm
```

##### NFS
If `nfs` is chosen as storage backend, modify `group_vars/osdsdock.yml`:
```yaml
enabled_backends: nfs
```

##### Ceph
If `ceph` is chosen as storage backend, modify `group_vars/osdsdock.yml`:
```yaml
enabled_backends: ceph # Change it according to the chosen backend. Supported backends include 'lvm', 'ceph', and 'cinder'.
```

Configure ```group_vars/ceph/all.yml``` with an example below:
```yml
ceph_origin: repository
ceph_repository: community
ceph_stable_release: luminous # Choose luminous as default version
public_network: "192.168.3.0/24" # Run 'ip -4 address' to check the ip address
cluster_network: "{{ public_network }}"
monitor_interface: eth1 # Change to the network interface on the target machine
devices: # For ceph devices, append ONE or MULTIPLE devices like the example below:
  #- '/dev/sda' # Ensure this device exists and available if ceph is chosen
  #- '/dev/sdb'  # Ensure this device exists and available if ceph is chosen
osd_scenario: collocated
```

##### Cinder
If `cinder` is chosen as storage backend, modify `group_vars/osdsdock.yml`:
```yaml
enabled_backends: cinder # Change it according to the chosen backend. Supported backends include 'lvm', 'ceph', and 'cinder'

# Use block-box install cinder_standalone if true, see details in:
use_cinder_standalone: true
```

Configure the auth and pool options to access cinder in `group_vars/cinder/cinder.yaml`. Do not need to make additional configure changes if using cinder standalone.

#### How to enable Telemetry installation
Update the file  `ansible/group_vars/telemetry.yml` and change the value of `enable_telemetry_tools` to `true`
```bash
# Do you need to install or clean up telemetry tools?
enable_telemetry_tools: false
```
**KNOWN ISSUE** (already fixed in `v0.6.1`)

Enabling telemetry tools will install Grafana. The package repository for Grafana has been moved and this causes the installation to fail.  
Until a fix is released you will have to make these modifications to enable telemetry and install opensds.    
Update the file `ansible/roles/telemetry-installer/scenarios/install_telemetry_tools.yml` after line number 274 and look for "install grafana". Replace with the content below.
```yml
# ---------start to install grafana---------
- name: install grafana
  shell: "{{ item }}"
  with_items:
    - curl https://packages.grafana.com/gpg.key | sudo apt-key add -
    - add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
    - apt-get update
    - apt install -y grafana
    - systemctl start grafana-server
  become: yes
```
Update the file `ansible/roles/telemetry-uninstaller/scenarios/clean_telemetry_tools.yml` after line number 17 and look for "clean grafana". Replace with the content below.
```yml
# ---------start to clean grafana---------
- name: clean grafana
  shell: "{{ item }}"
  with_items:
    - systemctl stop grafana-server
    - apt purge -y grafana
    - add-apt-repository -r "deb https://packages.grafana.com/oss/deb stable main"
  ignore_errors: yes
  become: yes
```
**Note**: If Telemetry or Grafana is already installed from the packagecloud.io repository, then apt-get update will fail. To fix this you have to remove the repository from the sources list by following the below steps:
1. `sudo ls /etc/apt/sources.list.d`
2. Look for your desired PPA here (usually grafana_stable) and then remove the PPA (usually grafana_stable) using the following command: 
3. `rm -i /etc/apt/sources.list.d/grafana_stable.list && rm -i /etc/apt/sources.list.d/grafana_stable.list.save`
4. Remove `package-cloud` reference from `/etc/apt/sources.list`  

#### How to enable Orchestration installation
Update the file `ansible/group_vars/orchestration.yml` and change the value of `enable_orchestration` to `true`
```bash
# Install Orchestration Manager (true/false)
enable_orchestration: false
```
### Set `HOST_IP` environment variable
The `HOST_IP` environment variable has to be set to your local machine IP address
```bash
export HOST_IP={your_real_host_ip}
echo $HOST_IP
```

### Check if the hosts can be reached
```bash
ansible all -m ping -i local.hosts
```

### Run opensds-ansible playbook to start deploy
```bash
ansible-playbook site.yml -i local.hosts
# You can use the -vvv option to enable verbose display and debug mode.
ansible-playbook site.yml -i local.hosts -vvv
```

## 2. How to test opensds cluster
### OpenSDS CLI
Firstly configure opensds CLI tool:
```bash
sudo cp /opt/opensds-hotpot-linux-amd64/bin/osdsctl /usr/local/bin/

export OPENSDS_ENDPOINT=http://{your_real_host_ip}:50040
export OPENSDS_AUTH_STRATEGY=keystone
export OS_AUTH_URL=http://{your_real_host_ip}/identity
export OS_USERNAME=admin
export OS_PASSWORD=opensds@123
export OS_TENANT_NAME=admin
export OS_PROJECT_NAME=admin
export OS_USER_DOMAIN_ID=default

osdsctl pool list # Check if the pool resource is available
```
#### Volume creation steps
Then create a default profile:
```
osdsctl profile create '{"name": "default", "description": "default policy", "storageType": "block"}'
```

Create a volume:
```
osdsctl volume create 1 --name=test-001
```

List all volumes:
```
osdsctl volume list
```

Delete the volume:
```
osdsctl volume delete <your_volume_id>
```

#### Fileshare creation steps
Create a default profiles
```
osdsctl profile create '{"name":"default_fileshare", "description":"default policy for fileshare", "storageType":"file"}'
```

Create a Fileshare
```
osdsctl fileshare create 1 -n "test_fileshare" -p <profile_id>
```
List all fileshare

```
osdsctl fileshare list
```
Delete the Fileshare
```
osdsctl fileshare delete <fileshare id>
```

### OpenSDS UI
OpenSDS UI dashboard is available at `http://{your_host_ip}:8088`, please login the dashboard using the default admin credentials: `admin/opensds@123`. Create `tenant`, `user`, and `profiles` as admin. Multi-Cloud service is also supported by dashboard.

Logout of the dashboard as admin and login the dashboard again as a non-admin user to manage storage resource:

#### Volume Service
* Create volume
* Create snapshot
* Expand volume size
* Create volume from snapshot
* Create volume group

#### FileShare service
* Create fileshare
* Create snapshot
* Set access permission on fileshare (ip based access permissions are allowed)

#### Multi Cloud Service
* Register object storage backend
* Create bucket
* Upload object
* Download object
* Migrate objects based on bucket across cloud
* Create lifecycle for buckets

We would be grateful if you could [report issues](https://github.com/opensds/opensds/issues) when you find some bug or issues.

## 3. How to purge and clean opensds cluster

### Run opensds-ansible playbook to clean the environment
```bash
ansible-playbook clean.yml -i local.hosts
# You can use the -vvv option to enable verbose display and debug mode.
ansible-playbook clean.yml -i local.hosts -vvv
```

### Run ceph-ansible playbook to clean ceph cluster if ceph is deployed
```bash
cd /opt/ceph-ansible
sudo ansible-playbook infrastructure-playbooks/purge-cluster.yml -i ceph.hosts
```

In addition, clean up the logical partition on the physical block device used by ceph, using the ```fdisk``` tool.

### Remove ceph-ansible source code (optional)
```bash
sudo rm -rf /opt/ceph-ansible
```
