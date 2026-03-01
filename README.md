# VMware Inventory Skill

Assess and inventory VMware environments for migration planning.

## Package URL

Use this URL in DuploCloud Skills UI:

```
https://github.com/parkand1/vmware-inventory-skill/archive/refs/heads/main.zip
```

Path: `skills/vmware-inventory`

## Contents

```
skills/vmware-inventory/
├── SKILL.md                          # Main skill definition
├── references/
│   ├── operations.md                 # CLI reference
│   └── official-links.md             # AWS documentation links
└── agents/
    └── openai.yaml                   # Agent metadata
```

## What's Covered

- vCenter connectivity (vSphere Client, PowerCLI, govc)
- VM inventory collection (RVTools, AWS Agentless Collector, PowerCLI, govc)
- Performance data analysis (CPU, memory, disk I/O, network throughput)
- Right-sizing guidance for AWS instance and EBS type selection
- Dependency mapping and network flow analysis
- Port group and VLAN-to-VM mapping
- Migration readiness assessment (OS, disk, network, boot mode)
- VMware Tools status validation
- Snapshot cleanup before migration
- ESXi host assessment and datastore usage
- Troubleshooting vCenter connectivity and collector issues
