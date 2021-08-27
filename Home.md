# How to build ganeti for bullseye with modulus patches

The following guide assumes that you begin with a fresh installation of debian bullseye.

1. Install the following packages:
`sudo apt-get install git build-essential devscripts quilt fakeroot wget`

2. Choose a working directory:
`cd ~/ && mkdir build && cd build`

3. Clone the modulus-sa/ganeti repo:
`git clone https://github.com/modulus-sa/ganeti.git`

4. Change into the ganeti sources directory and switch to the bullseye branch:
`cd ganeti && git checkout bullseye`

5. Create a git tag with a name that starts with 'v3.0', for example:
`git tag -a v3.0.1 -m 'v3.0.1'`

6. Create the debian control file from its template by running:
`debian/rules debian/control`

7. Install required build dependencies:
`sudo apt-get install dh-python pandoc python3-all ghc ghc-ghci cabal-install libghc-case-insensitive-dev libghc-curl-dev libghc-json-dev libghc-snap-server-dev libghc-network-dev libghc-parallel-dev libghc-utf8-string-dev libghc-deepseq-dev libghc-hslogger-dev libghc-cryptonite-dev libghc-text-dev libghc-hinotify-dev libghc-base64-bytestring-dev libghc-zlib-dev libghc-regex-pcre-dev libghc-attoparsec-dev libghc-vector-dev libghc-lifted-base-dev libghc-lens-dev libghc-psqueue-dev libghc-test-framework-quickcheck2-dev libghc-test-framework-hunit-dev libghc-temporary-dev libghc-old-time-dev libpcre3-dev libcurl4-openssl-dev python3-simplejson python3-pyparsing python3-openssl python3-bitarray python3-pyinotify python3-pycurl python3-paramiko python3-sphinx graphviz qemu-utils socat bash-completion`

8. Download current sources from master branch of ganeti/ganeti repo, and save to parent directory as 'ganeti_3.0.1+git20210422.orig.tar.gz'. This step will not work as-is if the master branch deviates from current state of 'bullseye' branch of this repository:
`wget https://github.com/ganeti/ganeti/archive/refs/heads/master.tar.gz -O ../ganeti_3.0.1+git20210422.orig.tar.gz`

9. Run 'git status'. The tree should be clean:
```
~/build/ganeti# git status
On branch bullseye
Your branch is up to date with 'origin/bullseye'.

nothing to commit, working tree clean
```

10. Ensure the source tarball is present in the parent directory with the correct filename:

```
~/build/ganeti# ls ../
ganeti  ganeti_3.0.1+git20210422.orig.tar.gz
```

11. Begin the build process with:
```
~/build/ganeti# debuild -us -uc -sa
```

# Minimal setup of openvswitch-dpdk-enabled ganeti
The purpose of this repo is mainly to implement support for backing ganeti instances with DPDK-accelerated NICs. Since the process is a little complicated, here's a minimal guide to get you started (all commands assume root):

1. Edit /etc/default/grub so that GRUB_CMDLINE_LINUX includes the following directives (this is only an example, adjust it to your needs, then you'll need to run update-grub as root and reboot):

> a. Enable hugespages and allocate as many as you need for the DPDK VMs, plus a few more for DPDK processes on the host. For example to allocate 28 hugepages of 1GiB each:
```
default_hugepagesz=1G hugepagesz=1G hugepages=28
```
> b. Isolate CPU cores so that no tasks are scheduled on them by the kernel. These cores will be used by DPDK polling threads for both VMs and the host. Do not isolate core 0, and try to isolate cores on CPUs closer to the NICs you'll be using (in terms of PCIe topology).
```
isolcpus=2,4,6,22,24,26 rcu_nocbs=2,4,6,22,24,26 nohz_full=2,4,6,22,24,26
```
> c. Depending on the type of your physical NICs, you'll need to bind them to some sort of stub driver. Usually that's the vfio-pci driver which requires the following options, but do check DPDK documentation for your host's NIC chipset:
```
iommu=pt intel_iommu=on
```
2. Install DPDK packages with:
`apt-get install openvswitch-common openvswitch-switch openvswitch-switch-dpdk dpdk-dev dpdk-doc dpdk-kmods-dkms`

3. Install DPDK poll mode driver for your card. Check DPDK documentation to see if your card is supported. For example, for cards normally working with the kernel's 'bnx2x' driver, you need to install:
`apt-get install librte-net-bnx2x21`

4. Make sure the vfio-pci module is loaded: `echo 'vfio-pci' >> /target/etc/modules-load.d/modules.conf ;`

5. DPDK poll mode drivers require specific NIC firmware versions. Keep in mind that you mind have to manually download these blobs if they aren't included in your distribution's packaging. For example, normally for bnx2x you would do:
`apt-get install firmware-bnx2x`
But current DPDK poll mode driver requires firmware version 7.13.11.0, which doesn't ship with this package. To get it manually, run: `cd /lib/firmware/bnx2x && wget https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/plain/bnx2x/bnx2x-e1h-7.13.11.0.fw && wget https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/plain/bnx2x/bnx2x-e2-7.13.11.0.fw`. Check DPDK documentation to determine firmware requirements for your NIC model.

6. This ganeti flavour expects some paths to be present for DPDK vhostuserclient sockets creation. Modify the openvswitch systemd service unit to create those:
```
mkdir -p /target/etc/systemd/system/openvswitch-switch.service.d
echo -e '[Service]\nExecStartPre=-/bin/mkdir /run/openvswitch/vhosts/\nExecStartPre=-/bin/chmod 1755 /run/openvswitch/vhosts/\nExecStartPre=-/bin/chown root:root /run/openvswitch/vhosts/' >> /target/etc/systemd/system/openvswitch-switch.service.d/override.conf

```

7. Reboot

8. Use dpdk-devbind.py to bind NICs to the vfio-pci driver. Note that you need to bind all NICs behind a PCIe switch, even if you don't intend to use them all with DPDK. For example:
```
dpdk-devbind --bind=vfio-pci eno1 && dpdk-devbind --bind=vfio-pci eno2
```

9. Configure debian networking for ovs-dpdk. This is a rather complex example employing LACP-controlled bonds of DPDK interfaces. In /etc/network/interfaces:
```
# The loopback network interface
auto lo
iface lo inet loopback
# The loopback network interface
auto lo
iface lo inet loopback

auto vswitch0
allow-ovs vswitch0
iface vswitch0 inet manual
  ovs-type OVSBridge
  ovs-extra set Open_vSwitch . other_config:dpdk-init=true other_config:dpdk-extra='-n 4' other_config:pmd-cpu-mask=0x5400054 other_config:dpdk-lcore-mask=0x200002 other_config:dpdk-socket-mem=2048,0 other_config:dpdk-hugepage-dir=/dev/hugepages other_config:vhost-sock-dir=vhosts -- set bridge vswitch0 datapath_type=netdev
  ovs-ports vuplink0 vlan1 vlan2

auto vuplink0
allow-vswitch0 vuplink0
iface vuplink0 inet manual
  ovs-bridge vswitch0
  ovs-type OVSBond
  ovs-bonds dpdk-eno1 dpdk-eno2
  ovs-options lacp=active bond_mode=balance-tcp other-config:lacp-fallback-ab=true other_config:lacp-time=fast other_config:bond-miimon-interval=100 other_config:bond_updelay=200
  ovs-extra set Interface dpdk-eno1 type=dpdk options:dpdk-devargs=0000:01:00.0 options:n_rxq=7 other_config:pmd-rxq-affinity='0:2,1:2,2:2,3:22,4:22,5:22,6:22' -- set Interface dpdk-eno2 type=dpdk options:dpdk-devargs=0000:01:00.1 options:n_rxq=7 other_config:pmd-rxq-affinity='0:4,1:4,2:4,3:24,4:24,5:24,6:24'

auto vlan1
allow-vswitch0 vlan1
iface vlan1 inet static
  ovs-type OVSIntPort
  ovs-bridge vswitch0
  ovs-options tag=1
  ovs-extra set interface ${IFACE} external-ids:iface-id=$(hostname -s)-${IFACE}-vif
  address .........
  netmask .........
  network .........
  gateway .........
  dns-nameservers .........

auto vlan2
allow-vswitch0 vlan2
iface vlan2 inet static
  ovs-type OVSIntPort
  ovs-bridge vswitch0
  ovs-options tag=2
  ovs-extra set interface ${IFACE} external-ids:iface-id=$(hostname -s)-${IFACE}-vif
  address .........
  netmask .........
  network .........
```
For more information on what these options do, refer to DPDK and openvswitch documentation, but the general idea is:

> a. Choose which cores to use for DPDK polling, and supply them with a bitmask as such: `other_config:pmd-cpu-mask=0x5400054`

> b. Set this to the number of memory channels of your CPU's memory controller: `other_config:dpdk-extra='-n 4'`

> c. Don't use isolated cores for this setting, this isn't very CPU intensive: `other_config:dpdk-lcore-mask=0x200002`

> d. Supply memory from hugepages from the same NUMA node as found in pmd-cpu-mask. In our example, 0x5400054 corresponds to cores 2,4,6,22,24,26, all of which reside on NUMA node 0. As a result we're only allocating hugepages from NUMA node 0 as such: `other_config:dpdk-socket-mem=2048,0`

> e. For each physical NIC used as a netdev with openvswitch-dpdk, supply its PCIe address as reported by `dpdk-devbind --status`, for example for eno1 of this configuration, the value is: `options:dpdk-devargs=0000:01:00.0`

> f. For each netdev, schedule the PMD polling threads to isolated cpu threads. These threads must also appear in 'pmd-cpu-mask', but don't use them all up. You'll need some CPU threads without scheduled PMD threads explicitly running on them. The reason is that when you start VMs with DPDK vhostuserclient interfaces, the resulting PMD threads will be automatically scheduled to unused cores specified in 'pmd-cpu-mask'. In this configuration we're scheduling all netdev threads to cores 2,22 and 4,24 which leaves cores 6 and 26 available for VM nic backends: `other_config:pmd-rxq-affinity='0:2,1:2,2:2,3:22,4:22,5:22,6:22'......pmd-rxq-affinity='0:4,1:4,2:4,3:24,4:24,5:24,6:24'`

10. Run `/usr/bin/ovsdb-tool create` and restart networking or reboot the machine

11. Proceed with ganeti installation as you normally would. The options required to enable dpdk-backed virtual NICs are (non-boolean values are just examples, with the exception of nic mode which must be set to `openvswitch-dpdk`):
```
  Hypervisor parameters:
    cpu_cores: 4
    cpu_mask: 8:28:10:30:12:32:14:34
    cpu_sockets: 1
    cpu_threads: 2
    fail_on_no_hp: True
    mem_optimize: True
    mem_path: /dev/hugepages
    nic_type: paravirtual
    vhost_net: True
    virtio_net_queues: 2
  Back-end parameters:
    vcpus: 8
  NICs:
    - nic/0:
      mode: openvswitch-dpdk
      link: vswitch0
      vlan: :5:50
```