# VMware Inventory Operations Reference

## PowerCLI Command Reference

### Connection Management
```powershell
# Connect to vCenter
Connect-VIServer -Server vcenter.domain.com -User admin@vsphere.local -Password '<password>'

# Connect to multiple vCenters
Connect-VIServer -Server vcenter1.domain.com, vcenter2.domain.com

# Disconnect
Disconnect-VIServer -Server vcenter.domain.com -Confirm:$false

# Check current connections
$global:DefaultVIServers
```

### VM Inventory
```powershell
# List all VMs
Get-VM

# List VMs with specific properties
Get-VM | Select Name, PowerState, NumCpu, MemoryGB, ProvisionedSpaceGB

# Filter by power state
Get-VM | Where-Object { $_.PowerState -eq 'PoweredOn' }

# Filter by cluster
Get-Cluster -Name 'Production' | Get-VM

# Filter by host
Get-VMHost -Name 'esxi01.domain.com' | Get-VM

# Filter by folder
Get-Folder -Name 'Web Servers' | Get-VM

# Filter by resource pool
Get-ResourcePool -Name 'Prod-Pool' | Get-VM

# Filter by name pattern
Get-VM -Name 'web-*'

# Get VM guest OS details
Get-VM | Select Name, @{N='GuestOS'; E={$_.Guest.OSFullName}}, @{N='ConfiguredOS'; E={$_.GuestId}}

# Get VM hardware version
Get-VM | Select Name, HardwareVersion

# Get VM boot type (BIOS/UEFI)
Get-VM | Select Name, @{N='Firmware'; E={$_.ExtensionData.Config.Firmware}}

# Get VM with all details
Get-VM -Name 'myvm' | Format-List *
```

### Disk Inventory
```powershell
# List all disks
Get-VM | Get-HardDisk | Select Parent, Name, CapacityGB, StorageFormat, DiskType, Filename

# Get SCSI controller info
Get-VM -Name 'myvm' | Get-ScsiController | Select Name, Type, BusSharingMode

# Get disk controller mapping
Get-VM | ForEach-Object {
    $vm = $_
    Get-HardDisk -VM $vm | Select @{N='VM'; E={$vm.Name}},
        Name, CapacityGB, StorageFormat,
        @{N='Controller'; E={
            $key = $_.ExtensionData.ControllerKey
            ($vm.ExtensionData.Config.Hardware.Device | Where-Object { $_.Key -eq $key }).DeviceInfo.Label
        }}
}

# Total disk usage per VM
Get-VM | Select Name,
    @{N='DiskCount'; E={(Get-HardDisk -VM $_).Count}},
    @{N='TotalGB'; E={[math]::Round((Get-HardDisk -VM $_ | Measure-Object -Property CapacityGB -Sum).Sum, 2)}}

# Thin vs thick provisioning report
Get-VM | Get-HardDisk | Group-Object StorageFormat | Select Name, Count
```

### Network Inventory
```powershell
# List all VM network adapters
Get-VM | Get-NetworkAdapter | Select Parent, Name, Type, NetworkName, MacAddress, ConnectionState

# List port groups
Get-VirtualPortGroup | Select Name, VLanId, @{N='vSwitch'; E={$_.VirtualSwitch.Name}}

# List distributed port groups
Get-VDPortGroup | Select Name, VlanConfiguration, @{N='vDSwitch'; E={$_.VDSwitch.Name}}

# VMs per port group
Get-VirtualPortGroup | ForEach-Object {
    $pg = $_
    [PSCustomObject]@{
        PortGroup = $pg.Name
        VLAN = $pg.VLanId
        VMCount = (Get-VM -PortGroup $pg -ErrorAction SilentlyContinue | Measure-Object).Count
    }
}

# VMs with multiple NICs
Get-VM | Where-Object { (Get-NetworkAdapter -VM $_).Count -gt 1 } |
    Select Name, @{N='NICCount'; E={(Get-NetworkAdapter -VM $_).Count}}
```

### Snapshot Inventory
```powershell
# List all snapshots
Get-VM | Get-Snapshot | Select VM, Name, Description, SizeGB, Created, IsCurrent

# VMs with snapshots older than 7 days
Get-VM | Get-Snapshot | Where-Object { $_.Created -lt (Get-Date).AddDays(-7) } |
    Select VM, Name, SizeGB, Created

# Total snapshot size
Get-VM | Get-Snapshot | Measure-Object -Property SizeGB -Sum |
    Select @{N='TotalSnapshotGB'; E={[math]::Round($_.Sum, 2)}}
```

### Performance Statistics
```powershell
# Available stat types
Get-StatType -Entity (Get-VM | Select -First 1)

# CPU usage (average %)
Get-Stat -Entity (Get-VM -Name 'myvm') -Stat cpu.usage.average -Start (Get-Date).AddDays(-7) -IntervalMins 60

# Memory usage (average %)
Get-Stat -Entity (Get-VM -Name 'myvm') -Stat mem.usage.average -Start (Get-Date).AddDays(-7) -IntervalMins 60

# Disk I/O (KBps)
Get-Stat -Entity (Get-VM -Name 'myvm') -Stat disk.read.average, disk.write.average -Start (Get-Date).AddDays(-7) -IntervalMins 60

# Network throughput (KBps)
Get-Stat -Entity (Get-VM -Name 'myvm') -Stat net.received.average, net.transmitted.average -Start (Get-Date).AddDays(-7) -IntervalMins 60

# Disk IOPS
Get-Stat -Entity (Get-VM -Name 'myvm') -Stat disk.numberRead.summation, disk.numberWrite.summation -Start (Get-Date).AddDays(-7) -IntervalMins 60

# Key stat names for migration sizing
# cpu.usage.average          — % CPU utilization
# cpu.usagemhz.average       — MHz consumed
# cpu.ready.summation        — ms CPU ready time (contention)
# mem.usage.average          — % memory utilization
# mem.active.average         — KB active memory
# mem.consumed.average       — KB consumed memory
# disk.read.average          — KBps read rate
# disk.write.average         — KBps write rate
# disk.numberRead.summation  — read IOPS
# disk.numberWrite.summation — write IOPS
# net.received.average       — KBps received
# net.transmitted.average    — KBps transmitted
```

## govc CLI Command Reference

### Connection and Navigation
```bash
# Set connection environment variables
export GOVC_URL=vcenter.domain.com
export GOVC_USERNAME=admin@vsphere.local
export GOVC_PASSWORD='password'
export GOVC_INSECURE=true
export GOVC_DATACENTER=Datacenter1    # optional, default datacenter

# Verify connection
govc about

# Browse inventory
govc ls /
govc ls /datacenter/
govc ls /datacenter/vm
govc ls /datacenter/host
govc ls /datacenter/network
govc ls /datacenter/datastore
```

### VM Operations
```bash
# List all VMs
govc find / -type m

# VM info (summary)
govc vm.info /datacenter/vm/myvm

# VM info (JSON for parsing)
govc vm.info -json /datacenter/vm/myvm

# VM info for all VMs
govc vm.info /datacenter/vm/*

# Filter by power state
govc find / -type m -runtime.powerState poweredOn
govc find / -type m -runtime.powerState poweredOff

# Get VM guest info
govc vm.info -e /datacenter/vm/myvm | grep -i guest

# Get VM IP address
govc vm.ip /datacenter/vm/myvm

# List VM devices
govc device.ls -vm /datacenter/vm/myvm

# Get specific device info
govc device.info -vm /datacenter/vm/myvm disk-1000-0
govc device.info -vm /datacenter/vm/myvm ethernet-0

# List VM snapshots
govc snapshot.tree -vm /datacenter/vm/myvm
```

### Host Operations
```bash
# List hosts
govc ls /datacenter/host/cluster/*

# Host info
govc host.info /datacenter/host/cluster/esxi01.domain.com

# Host info (JSON)
govc host.info -json /datacenter/host/cluster/esxi01.domain.com

# List VMs on a host
govc host.info /datacenter/host/cluster/esxi01.domain.com | grep 'VMs'
```

### Datastore Operations
```bash
# List datastores
govc datastore.ls

# Datastore info
govc datastore.info

# Datastore info for specific datastore
govc datastore.info datastore1

# Browse datastore files
govc datastore.ls -ds datastore1 /

# Datastore usage
govc datastore.info -json | jq '.datastores[] | {name: .name, capacity: .summary.capacity, freeSpace: .summary.freeSpace}'
```

### Network Operations
```bash
# List networks
govc ls /datacenter/network

# Network info
govc object.collect /datacenter/network/VM_Network

# Find VMs on a network
govc find / -type m -network "VM Network"
```

### Bulk Export
```bash
# Export all VM info to JSON
govc find / -type m | while read vm; do
    govc vm.info -json "$vm"
done > all_vms.json

# Export VM list with key fields
govc find / -type m | while read vm; do
    govc vm.info -json "$vm" | jq -r '[.virtualMachines[0].name, .virtualMachines[0].config.hardware.numCPU, .virtualMachines[0].config.hardware.memoryMB, .virtualMachines[0].runtime.powerState] | @csv'
done > vm_inventory.csv
```

## esxcli Commands for Host Assessment

### System Information
```bash
# ESXi version
esxcli system version get

# Hostname
esxcli system hostname get

# System time
esxcli system time get

# System UUID
esxcli system uuid get

# Boot device
esxcli system boot device get

# Installed VIBs (patches)
esxcli software vib list

# Acceptance level
esxcli software acceptance get
```

### Hardware Information
```bash
# CPU info
esxcli hardware cpu global get
esxcli hardware cpu list

# Memory info
esxcli hardware memory get

# PCI devices
esxcli hardware pci list

# Platform/system info (manufacturer, model, serial)
esxcli hardware platform get

# BIOS info
esxcli hardware bootdevice list
```

### Storage Information
```bash
# Filesystem list (datastores)
esxcli storage filesystem list

# NFS mounts
esxcli storage nfs list

# SCSI devices
esxcli storage core device list

# Storage adapters
esxcli storage core adapter list

# Multipath info
esxcli storage nmp device list

# VMFS volumes
esxcli storage vmfs extent list
```

### Network Information
```bash
# Physical NIC list
esxcli network nic list

# NIC driver info
esxcli network nic get -n vmnic0

# IP configuration
esxcli network ip interface list
esxcli network ip interface ipv4 get

# DNS configuration
esxcli network ip dns server list
esxcli network ip dns search list

# VMkernel interfaces
esxcli network ip interface list

# vSwitch info
esxcli network vswitch standard list
esxcli network vswitch dvs vmware list

# Firewall rules
esxcli network firewall ruleset list
```

### VM Process Information
```bash
# Running VMs
esxcli vm process list

# Kill a VM process (emergency only)
esxcli vm process kill --type=soft --world-id=<WORLD_ID>
```

## RVTools Usage Guide

### Installation and Setup
1. Download the latest RVTools installer from https://www.robware.net/rvtools/.
2. Install on a Windows machine with .NET Framework 4.6.2+.
3. Machine must have network access to vCenter on TCP 443.
4. Run as administrator for full functionality.

### Connecting to vCenter
1. Launch RVTools.
2. File > Connect (or use the connection dialog on startup).
3. Enter vCenter FQDN or IP (not ESXi host directly for full inventory).
4. Enter credentials: `user@domain` or `domain\user`.
5. Select authentication type: vSphere (default) or Windows.

### Key Sheets for Migration Planning

| Sheet | Migration Use |
|-------|--------------|
| vInfo | Primary inventory: VM names, OS, CPU, RAM, disk, power state, VMware Tools |
| vCPU | CPU right-sizing: usage %, ready %, allocation |
| vMemory | Memory right-sizing: active vs allocated, balloon, swap |
| vDisk | Disk sizing: VMDK sizes, thin/thick, controllers |
| vNetwork | Network mapping: port groups, VLANs, IPs |
| vHost | Host capacity planning: ESXi version, hardware specs |
| vPartition | OS partition layout: for disk mapping to EBS |
| vSnapshot | Snapshot cleanup list: must remove before migration |
| vHealth | Environment health: config issues, alarms |
| vMultipath | Storage multipath config |
| vCD | CD/DVD drives (disconnect before migration) |
| vFloppy | Floppy drives (disconnect before migration) |
| vTools | VMware Tools version and status detail |

### Exporting Data
- Export all tabs: File > Export all to xlsx.
- Export single tab: right-click tab > Export to CSV.
- Command line export (unattended):
```cmd
RVTools.exe -s vcenter.domain.com -u user@domain -p password -c ExportAll2xlsx -d C:\exports -f inventory.xlsx
```

### Automation with RVToolsSrv (scheduled exports)
```cmd
RVToolsSrv.exe -s vcenter.domain.com -u user@domain -p password -c ExportAll2xlsx -d C:\exports -f "inventory_%DATE%.xlsx"
```

## AWS Agentless Collector Deployment

### Prerequisites
- AWS account with Migration Hub enabled.
- IAM user or role with `AWSApplicationDiscoveryAgentlessCollectionAccess` policy.
- vCenter 5.5 or later.
- vCenter account with read-only permissions.
- Network: Collector VM must reach vCenter (TCP 443) and AWS endpoints (TCP 443).

### Deployment Steps
1. Navigate to AWS Console > Migration Hub > Discover > Data collectors > Agentless collector.
2. Download the OVA file.
3. In vCenter: right-click datacenter > Deploy OVF Template.
4. Select the downloaded OVA.
5. Choose compute resource, storage, and network.
6. Network requirements: DHCP or configure static IP.
7. Power on the collector VM.
8. Access collector console: `https://<collector-ip>`.
9. Configure vCenter connection:
   - vCenter FQDN/IP
   - Username with read-only role
   - Password
10. Configure AWS connection:
    - AWS Region (e.g., us-east-1)
    - Access Key ID
    - Secret Access Key
11. Start data collection.
12. Verify: wait 60-90 minutes, then check Migration Hub > Discover > Servers.

### Data Fields Collected by Agentless Collector

#### Server/VM Information
- VM name (internal reference ID)
- VM managed object reference (moRef)
- Power state
- Datacenter name
- Cluster name
- ESXi host name
- Resource pool
- Folder path
- Annotation/notes

#### Hardware Configuration
- Number of CPUs
- Number of cores
- CPU speed (MHz)
- Memory allocated (MB)
- Total disk capacity (GB)
- Number of disks
- Disk provisioned size
- Disk storage format (thin/thick)

#### Operating System
- Guest OS full name
- Guest OS family
- Guest OS version/ID

#### Network Configuration
- Number of NICs
- NIC types (VMXNET3, E1000, etc.)
- MAC addresses
- IP addresses (IPv4, IPv6)
- Port group names
- VLAN IDs
- Network names

#### VMware-Specific
- VMware Tools status (running, not running, not installed)
- VMware Tools version
- Hardware version (vmx-XX)
- VM UUID
- BIOS UUID
- Firmware type (BIOS/EFI)

#### Performance Metrics (collected over time)
- CPU utilization (average, peak)
- Memory utilization (average, peak)
- Disk read/write throughput
- Disk read/write IOPS
- Network in/out throughput
- Disk free space

## VM Compatibility Matrix

### Supported Operating Systems for MGN

| OS | Versions | Notes |
|----|----------|-------|
| Amazon Linux | 2, 2023 | Native support |
| RHEL | 7.0-7.9, 8.0-8.9, 9.0-9.3 | Requires kernel 3.10+ |
| CentOS | 7.0-7.9, 8.0-8.5 | Stream not supported |
| Ubuntu | 16.04, 18.04, 20.04, 22.04, 24.04 | LTS versions |
| SLES | 12 SP5, 15 SP1-SP5 | |
| Debian | 9, 10, 11, 12 | |
| Oracle Linux | 7.0-7.9, 8.0-8.9, 9.0-9.3 | UEK and RHCK kernels |
| Fedora | 37, 38, 39 | |
| Kali Linux | 2020+ | |
| Windows Server | 2008 R2, 2012, 2012 R2, 2016, 2019, 2022 | 2008 R2 limited support |
| Windows Desktop | 7, 8.1, 10, 11 | BYOL only |

### Disk Requirements

| Parameter | Limit |
|-----------|-------|
| Max disks per source server | 60 |
| Max single disk/volume size | 64 TB |
| Min boot disk size | 1 GB |
| Supported partition tables | MBR, GPT |
| Supported filesystems (Linux) | ext2, ext3, ext4, xfs, btrfs |
| Supported filesystems (Windows) | NTFS, ReFS |
| Dynamic disks (Windows) | Not supported |
| Encrypted volumes (BitLocker) | Must decrypt before migration |
| Software RAID (Linux md) | Supported |
| LVM (Linux) | Supported |
| NFS/CIFS mounts | Not replicated (external storage) |

### Boot Mode Support

| Source Boot Mode | Target Boot Mode | Notes |
|-----------------|-----------------|-------|
| BIOS (legacy) | BIOS | Default conversion |
| UEFI | UEFI | Requires Nitro instance type |
| UEFI + Secure Boot | UEFI (no Secure Boot) | Disable Secure Boot before migration |

### Network Requirements for Source VMs

| Requirement | Detail |
|-------------|--------|
| Outbound TCP 443 | To MGN endpoint: mgn.REGION.amazonaws.com |
| Outbound TCP 1500 | To replication server in staging subnet |
| DNS resolution | Must resolve AWS endpoints |
| Proxy support | Supported via agent configuration |
| IPv4 required | Agent requires IPv4 connectivity |
| IPv6 | Optional, for dual-stack targets |
