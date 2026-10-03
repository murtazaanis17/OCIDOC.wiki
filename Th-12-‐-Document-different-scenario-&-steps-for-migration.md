# Document Different Scenarios & Steps for Migration

Migration means moving applications, workloads, data, or infrastructure from a source environment to a target environment.

## Migration Scenarios

| Migration | Scenario |
|---|---|
| Migration 1 | Same Cloud → Same Tenancy → Inter-Region |
| Migration 2 | Same Cloud → Inter-Tenancy |
| Migration 3 | Inter-Cloud Migration |
| Migration 4 | On-Premises → Cloud |

---

# 1. Same Cloud - Same Tenancy - Inter-Region Migration

### Scenario

Move workload from one OCI region to another region within the same tenancy.

```text
              SAME OCI TENANCY
                     |
          +----------+----------+
          |                     |
      Region A              Region B
    US-Ashburn             US-Phoenix
          |                     |
   Source Workload       Target Workload
```

### Migration Flow

```text
Source Assessment
       ↓
Target Region Planning
       ↓
Network & Security Setup
       ↓
Data Replication / Migration
       ↓
Application Migration
       ↓
Testing
       ↓
DNS / LB Cutover
       ↓
Monitoring
```

### Key Points

- Same OCI tenancy
- Different OCI regions
- Networking may need to be recreated
- Data must be replicated or migrated
- Validate application before cutover
- Keep rollback plan ready

**Common Use Case:** Disaster Recovery / Regional Migration

---

# 2. Inter-Tenancy Migration - Same Cloud

### Scenario

Move workloads from one OCI tenancy to another OCI tenancy.

```text
                 OCI CLOUD
                     |
          +----------+----------+
          |                     |
   Source Tenancy        Target Tenancy
          |                     |
      Workloads   ───────→   Workloads
```

### Migration Flow

```text
Source Assessment
       ↓
Prepare Target Tenancy
       ↓
IAM & Compartments
       ↓
VCN & Networking
       ↓
Connectivity
       ↓
Data Migration
       ↓
Resource Migration / Recreation
       ↓
Testing
       ↓
Cutover
```

### Key Points

- Source and target are separate tenancies
- IAM policies must be configured in target tenancy
- Compartments and networking may need to be recreated
- Resource OCIDs are different
- Data migration method depends on the resource
- Validate access and application connectivity

**Common Use Case:** Company acquisition / Tenancy restructuring

---

# 3. Inter-Cloud Migration

### Scenario

Move workloads from one cloud provider to another cloud provider.

```text
       AWS / Azure / GCP
              |
              | Migration
              ↓
             OCI
              |
        +-----+-----+
        |           |
     Compute      Storage
        |           |
     Database    Networking
```

### Example Service Mapping

```text
Source Cloud             OCI
-----------              -----------
Compute            →     Compute
Virtual Network    →     VCN
Object Storage     →     Object Storage
Block Storage      →     Block Volume
IAM                →     IAM
Load Balancer      →     Load Balancer
KMS                →     Vault
Monitoring         →     Monitoring
```

### Migration Flow

```text
Source Discovery
       ↓
Service Mapping
       ↓
OCI Architecture Design
       ↓
OCI Environment Setup
       ↓
Connectivity
       ↓
Data Migration
       ↓
Application Deployment
       ↓
Testing
       ↓
Cutover
```

### Key Points

- Cloud services may have different architectures
- Service mapping is required
- Some workloads may require redesign
- Connectivity between clouds may be required
- Migrate data and application dependencies
- Test security, performance and functionality

**Common Use Case:** AWS / Azure / GCP → OCI

---

# 4. On-Premises to Cloud Migration

### Scenario

Move applications and infrastructure from an on-premises data center to OCI.

```text
        ON-PREMISES
        DATA CENTER
             |
      +------+------+
      |             |
  Application    Database
             |
        VPN / FastConnect
             |
            DRG
             |
            VCN
             |
      +------+------+
      |             |
   Compute       Database
             |
          OCI CLOUD
```

### Migration Flow

```text
On-Prem Discovery
       ↓
Dependency Assessment
       ↓
Migration Strategy
       ↓
OCI Architecture
       ↓
VPN / FastConnect
       ↓
OCI Environment Setup
       ↓
Data Migration
       ↓
Application Migration
       ↓
Testing
       ↓
DNS / Traffic Cutover
       ↓
Monitoring
```

### Migration Strategies

| Strategy | Description |
|---|---|
| Rehost | Move with minimal changes |
| Replatform | Make limited platform changes |
| Refactor | Redesign / modernize application |
| Retain | Keep workload on-premises |
| Retire | Remove workload |

### Key Points

- Identify application dependencies
- Plan IP addressing and routing
- Establish hybrid connectivity
- Consider RTO, RPO and downtime
- Synchronize data before cutover
- Maintain rollback plan
- Monitor after migration

**Common Use Case:** Data Center → OCI Cloud

---

# Common Migration Lifecycle

```text
        DISCOVER
           ↓
         ASSESS
           ↓
          PLAN
           ↓
         DESIGN
           ↓
          BUILD
           ↓
        MIGRATE
           ↓
          TEST
           ↓
         CUTOVER
           ↓
        MONITOR
           ↓
       DECOMMISSION
```

# Common Migration Checklist

```text
[ ] Source Assessment
[ ] Dependency Mapping
[ ] Target Architecture
[ ] Network Design
[ ] IAM & Security
[ ] Data Migration
[ ] Application Migration
[ ] Testing
[ ] Cutover Plan
[ ] Rollback Plan
[ ] Monitoring
[ ] Source Decommissioning
```

# Important Migration Parameters

```text
RTO       → Required recovery time
RPO       → Acceptable data loss
Downtime  → Expected service interruption
Data Size → Amount of data to migrate
Bandwidth → Available transfer capacity
Security  → IAM / Firewall / Encryption
Rollback  → Plan to return to source environment
```

# Interview Answer

Migration generally starts with assessing the source environment and its dependencies. Then we design and prepare the target environment, establish the required connectivity, migrate data and workloads, perform testing, execute the cutover, monitor the target environment, and finally decommission the source environment after successful validation.