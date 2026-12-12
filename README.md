# aws-vpc-networking-foundation
# AWS VPC Networking Foundation

A hands-on AWS networking project focused on designing, manually implementing, testing, and managing a secure multi-AZ VPC using the AWS Management Console and Terraform.

## 1. Project Overview

This project establishes a foundational AWS network architecture and demonstrates how AWS networking components work together.

The implementation covers:

- Amazon VPC
- IPv4 CIDR planning
- Public and private subnets
- Availability Zones
- Internet Gateway (IGW)
- Route tables and routes
- Route-table associations
- Security Groups (SGs)
- Network Access Control Lists (NACLs)
- Stateful vs. stateless traffic filtering
- Inbound and outbound traffic
- Ephemeral ports
- Resource tagging
- Terraform configuration
- Importing manually created infrastructure into Terraform state
- Infrastructure drift detection and reconciliation

**AWS Region:** `us-east-1`

**Environment:** `dev`

**VPC CIDR:** `10.10.0.0/16`

## 2. Architecture

The network is designed across two Availability Zones to provide a foundation for high availability and workload separation.

### Network layout

| Component | CIDR / Configuration | Availability Zone |
|---|---|---|
| VPC | `10.10.0.0/16` | Regional |
| Public Subnet A | `10.10.1.0/24` | `us-east-1a` |
| Public Subnet B | `10.10.2.0/24` | `us-east-1b` |
| Private Subnet A | `10.10.11.0/24` | `us-east-1a` |
| Private Subnet B | `10.10.12.0/24` | `us-east-1b` |

### Subnet responsibilities

**Public subnets**

- Intended for internet-facing resources.
- Have a route to the Internet Gateway through the public route table.
- Automatically assign public IPv4 addresses to launched instances when configured.
- Suitable for resources such as internet-facing load balancers and public-facing bastion hosts.

**Private subnets**

- Intended for internal application and database resources.
- Do not automatically assign public IPv4 addresses.
- Use private route tables.
- Have no configured NAT Gateway or internet default route in this foundation.

A subnet is not public merely because it is named public. Its routing configuration must provide a route to an Internet Gateway, and the resource must have appropriate addressing and security permissions.

## 3. Amazon VPC

A Virtual Private Cloud (VPC) is a logically isolated network in AWS where resources can be deployed.

The VPC provides:

- An isolated IPv4 address space.
- Subnet segmentation.
- Routing.
- Network security boundaries.
- Connectivity between resources inside the VPC.

### VPC configuration

| Setting | Value |
|---|---|
| Name | `aws-vpc-foundation-dev` |
| CIDR | `10.10.0.0/16` |
| Region | `us-east-1` |
| Instance tenancy | Default |
| DNS resolution | Enabled |
| DNS hostnames | Enabled |
| IPv6 | Not configured |

### DNS support

**DNS resolution (`enableDnsSupport`)**

Allows resources inside the VPC to use AWS-provided DNS resolution.

**DNS hostnames (`enableDnsHostnames`)**

Allows instances with public IPv4 addresses to receive public DNS hostnames and supports DNS hostname functionality inside the VPC.

Both settings were enabled for this VPC.

## 4. Subnet Design

A subnet is a range of IP addresses within a VPC.

Subnets are created inside a single Availability Zone.

This project uses four subnets across two Availability Zones.

### Public subnet configuration

| Subnet | CIDR | AZ | Auto-assign public IPv4 |
|---|---|---|---|
| Public A | `10.10.1.0/24` | `us-east-1a` | Enabled |
| Public B | `10.10.2.0/24` | `us-east-1b` | Enabled |

### Private subnet configuration

| Subnet | CIDR | AZ | Auto-assign public IPv4 |
|---|---|---|---|
| Private A | `10.10.11.0/24` | `us-east-1a` | Disabled |
| Private B | `10.10.12.0/24` | `us-east-1b` | Disabled |

### Why use multiple Availability Zones?

Using two Availability Zones provides:

- Better availability.
- Failure isolation.
- A foundation for distributing application resources.
- Support for multi-AZ application architectures.

## 5. Internet Gateway

An Internet Gateway (IGW) enables communication between a VPC and the internet when routing and security rules permit it.

The Internet Gateway was manually created and attached to the VPC.

### Important concepts

An Internet Gateway:

- Is attached to a VPC.
- Supports internet connectivity for resources with appropriate public addressing.
- Is a target for routes such as `0.0.0.0/0`.
- Does not independently make every subnet internet-accessible.

For internet connectivity, the subnet's associated route table must contain an appropriate route to the IGW.

## 6. Route Tables and Routing

A route table contains rules that determine where network traffic is directed.

Every VPC has a main route table. Additional custom route tables can be created and associated with subnets.

### Local route

AWS automatically creates a local route in a VPC route table.

For this VPC:

| Destination | Target |
|---|---|
| `10.10.0.0/16` | `local` |

This route allows communication between resources within the VPC, subject to network security controls.

### Public route table

The public route table is associated with both public subnets.

| Destination | Target | Purpose |
|---|---|---|
| `10.10.0.0/16` | `local` | Internal VPC communication |
| `0.0.0.0/0` | Internet Gateway | Internet-bound traffic |

The default route directs traffic that does not match a more specific route toward the Internet Gateway.

### Private route tables

Two private route tables were created, one for each private subnet.

Both contain the local VPC route:

| Destination | Target |
|---|---|
| `10.10.0.0/16` | `local` |

There is no NAT Gateway or `0.0.0.0/0` internet route in this foundation.

### Route-table associations

The intended subnet associations are:

| Subnet | Associated route table |
|---|---|
| Public A | Public route table |
| Public B | Public route table |
| Private A | Private route table A |
| Private B | Private route table B |

### Main route table

The AWS-created main route table was inspected using Terraform as a data source.

A Terraform data source reads existing infrastructure. It does not independently create or manage the resource.

## 7. Security Groups

A Security Group is a stateful virtual firewall attached to AWS resources such as EC2 instances and network interfaces.

Security Groups control inbound and outbound traffic.

### Important Security Group concepts

1. Security Groups are stateful.
2. Allowed inbound connections automatically permit their response traffic.
3. Allowed outbound connections automatically permit their response traffic.
4. Security Group rules support allow rules, not explicit deny rules.
5. Multiple Security Groups attached to a resource have their allowed rules combined.
6. Security Groups can reference other Security Groups as traffic sources or destinations.

### Application networking Security Group design

The application networking design uses three logical Security Groups.

#### ALB Security Group

Purpose: Control traffic entering the application through the load balancer.

| Direction | Protocol | Port | Source / Destination |
|---|---|---|---|
| Inbound | TCP | 80 | `0.0.0.0/0` |
| Inbound | TCP | 443 | `0.0.0.0/0` |
| Outbound | TCP | 8080 | Application Security Group |

#### Application Security Group

Purpose: Permit application traffic only from the load balancer.

| Direction | Protocol | Port | Source / Destination |
|---|---|---|---|
| Inbound | TCP | 8080 | ALB Security Group |
| Outbound | TCP | 3306 | Database Security Group |

#### Database Security Group

Purpose: Restrict database access to authorized application resources.

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 3306 | Application Security Group |

These rules represent the intended application traffic chain. They are an architecture reference, not evidence that an application or database has already been deployed and tested.

### Why reference Security Groups instead of public CIDRs?

Referencing the ALB Security Group in the application rule ensures that application traffic is accepted from resources associated with that Security Group rather than opening application port `8080` to the entire internet.

Similarly, the database should accept traffic from the application Security Group rather than from arbitrary internet addresses.

## 8. Network Access Control Lists (NACLs)

A Network Access Control List is a subnet-level network firewall.

NACLs control inbound and outbound traffic for the subnets associated with them.

Unlike Security Groups, NACLs are stateless.

### Security Group vs. NACL

| Feature | Security Group | Network ACL |
|---|---|---|
| Scope | Resource / network interface | Subnet |
| Stateful | Yes | No |
| Inbound rules | Yes | Yes |
| Outbound rules | Yes | Yes |
| Allow rules | Yes | Yes |
| Explicit deny rules | No | Yes |
| Rule evaluation | All applicable rules combine | Lowest numbered matching rule first |
| Return traffic | Automatically allowed | Must be explicitly permitted |

### Stateless traffic filtering

Because NACLs are stateless, inbound and outbound traffic must be configured independently.

For example:

If an inbound rule allows TCP traffic on port `8080`, the corresponding response traffic is not automatically allowed.

The outbound NACL must also permit the response traffic.

### Rule evaluation order

NACL rules are evaluated in ascending numerical order.

The lowest numbered matching rule is applied first.

For example:

| Rule number | Action | Protocol | Purpose |
|---|---|---|---|
| 100 | ALLOW | TCP | Permit the required application traffic |
| 110 | ALLOW | TCP | Permit required return traffic |
| 120 | DENY | TCP | Block a specified traffic range |

The example illustrates rule ordering; actual rule numbers and CIDR ranges must match the implemented NACL configuration.

The first matching rule determines the result. Later rules are not evaluated for that packet.

### Default deny behavior

Every custom NACL has a final `*` rule.

If traffic does not match an earlier rule, it is denied.

This is why required traffic must be explicitly allowed.

### Ephemeral ports

Ephemeral ports are temporary client-side ports used for TCP and UDP communication.

For many Linux TCP client connections, the commonly used ephemeral port range is:

`1024-65535`

The actual range can vary by operating system and configuration.

Example:

1. A client connects to a server on TCP port `8080`.
2. The client selects a temporary source port, for example `49152`.
3. The server responds to the client's temporary port.
4. A stateless NACL must permit the response traffic in the reverse direction.

Therefore, a NACL design must account for ephemeral ports when allowing return traffic.

### Public and private NACLs

The networking lab uses two custom NACLs.

**Public NACL**

Associated with both public subnets.

Its rules must account for:

- Required inbound public application traffic.
- Required outbound traffic.
- Return traffic using ephemeral ports.
- Explicit deny rules where required.

**Private NACL**

Associated with both private subnets.

Its rules must account for:

- Required traffic from authorized application network ranges.
- Application communication.
- Database communication where applicable.
- Return traffic using ephemeral ports.
- Explicit deny rules where required.

### NACL subnet associations

A custom NACL must be associated with the relevant subnet to apply its rules.

The intended associations are:

| NACL | Subnets |
|---|---|
| Public NACL | Public A and Public B |
| Private NACL | Private A and Private B |

A subnet can be associated with only one NACL at a time.

### Important NACL troubleshooting principle

A Security Group may allow traffic while a NACL blocks it.

Successful connectivity requires the complete traffic path to permit both the forward and return directions.

For example, application connectivity can fail even when the inbound application port is allowed if the NACL does not permit the required return traffic.

## 9. Understanding the Complete Traffic Flow

The intended application architecture follows this traffic chain:

```text
Internet
   |
   v
Internet Gateway
   |
   v
Public Subnets
   |
   v
Application Load Balancer
   |
   | TCP 8080
   v
Private Application Subnets
   |
   | TCP 3306
   v
Private Database Subnets
```

### Traffic flow 1: Internet to application

1. A client sends a request to the public endpoint.
2. The Internet Gateway provides the VPC internet connectivity path.
3. The public route table directs internet-bound traffic through the IGW.
4. The ALB Security Group permits the configured inbound port.
5. The public subnet NACL must permit the required traffic.
6. The ALB forwards the request to the application target on TCP port `8080`.

### Traffic flow 2: ALB to application

1. The ALB sends traffic to the application target.
2. The ALB Security Group permits outbound TCP `8080`.
3. The application Security Group permits inbound TCP `8080` from the ALB Security Group.
4. The relevant subnet NACLs must permit forward and return traffic.

### Traffic flow 3: Application to database

1. The application initiates a database connection.
2. The application Security Group permits outbound TCP `3306`.
3. The database Security Group permits inbound TCP `3306` from the application Security Group.
4. The private subnet NACLs must permit both directions.
5. The database remains inaccessible directly from the public internet.

These flows describe the intended application architecture. Actual application connectivity requires deployed workloads and successful tests.

## 10. AWS Resource Tagging

A consistent tagging strategy was applied to the networking resources.

| Tag | Value |
|---|---|
| Project | `aws-vpc-networking-foundation` |
| Environment | `dev` |
| Owner | `CloudForge-Lab` |
| ManagedBy | `Manual` |
| Name | Resource-specific name |

Tags help with:

- Resource identification.
- Cost allocation.
- Environment separation.
- Ownership tracking.
- Infrastructure management.

The `ManagedBy` tag should be updated consistently when management ownership transitions from manual configuration to Terraform.

## 11. Manual AWS Console Implementation

The networking infrastructure was manually created through the AWS Management Console before Terraform management.

The implementation sequence was:

1. Select the AWS region `us-east-1`.
2. Create the VPC using `10.10.0.0/16`.
3. Enable DNS resolution and DNS hostnames.
4. Create two public subnets.
5. Create two private subnets.
6. Enable public IPv4 auto-assignment on public subnets.
7. Create an Internet Gateway.
8. Attach the Internet Gateway to the VPC.
9. Create the public route table.
10. Add the public default route to the Internet Gateway.
11. Create two private route tables.
12. Associate each subnet with the correct route table.
13. Create the required Security Groups.
14. Create custom public and private NACLs.
15. Configure inbound and outbound NACL rules.
16. Associate each custom NACL with its intended subnets.
17. Apply standard resource tags.
18. Inspect the configuration and resource associations.

## 12. Terraform Implementation

After manual infrastructure creation, Terraform was used to describe and manage the existing resources.

### Terraform toolchain

| Tool | Version / Constraint |
|---|---|
| Terraform | `1.17.3` |
| AWS Provider | `6.75.0` |
| Provider constraint | `~> 6.66` |
| AWS Region | `us-east-1` |

### Terraform file structure

```text
terraform/
├── .gitignore
├── .terraform.lock.hcl
├── main.tf
├── network-acls.tf
├── outputs.tf
├── providers.tf
├── security.tf
├── variables.tf
└── versions.tf
```

### Terraform responsibilities

**main.tf**

Defines the core VPC networking resources, including:

- VPC
- Subnets
- Internet Gateway
- Route tables
- Routes
- Route-table associations
- Main route table data source

**security.tf**

Defines:

- Security Groups
- Security Group ingress rules
- Security Group egress rules

**network-acls.tf**

Defines:

- Custom public NACL
- Custom private NACL
- Inbound NACL rules
- Outbound NACL rules
- NACL subnet associations

**providers.tf**

Configures the AWS provider.

**versions.tf**

Defines Terraform and provider version requirements.

**variables.tf**

Defines reusable input variables.

**outputs.tf**

Exposes useful infrastructure outputs.

### Terraform initialization and validation

```bash
terraform init
terraform fmt -recursive
terraform validate
```

These commands initialize the working directory, format configuration files and validate the Terraform configuration.

## 13. Importing Existing AWS Infrastructure

The infrastructure was manually created first.

Terraform import was then used to bring existing AWS resources under Terraform state management.

Importing does not create another AWS resource. It associates an existing resource with a Terraform resource address in state.

### Import workflow

1. Inspect the existing AWS resources.
2. Write the corresponding Terraform resource blocks.
3. Identify the actual AWS resource IDs.
4. Import each resource into the correct Terraform address.
5. Verify the imported resources using `terraform state list`.
6. Compare the Terraform configuration with the actual AWS configuration.
7. Run `terraform plan`.
8. Correct any unintended differences.

### Resource import considerations

- VPCs and subnets require their actual AWS IDs.
- Internet Gateways require the IGW ID.
- Route tables require their route-table IDs.
- Route-table associations require the appropriate subnet and route-table identifiers.
- Security Groups and standalone Security Group rules must be imported using the corresponding provider-supported import identifiers.
- NACLs, NACL rules and NACL subnet associations must be represented and imported separately when using separate Terraform resource types.

The Terraform configuration and import identifiers must match the actual AWS resources.

## 14. Terraform State and Drift Reconciliation

Terraform state records the relationship between Terraform resource addresses and real infrastructure.

### Important commands

```bash
terraform state list
```

Lists resources tracked in the current Terraform state.

```bash
terraform state show <resource-address>
```

Displays the details recorded for a particular resource.

```bash
terraform plan
```

Compares the desired configuration with the actual infrastructure and state.

### Successful reconciliation

The recorded reconciliation checkpoint returned:

```text
No changes. Your infrastructure matches the configuration.
```

This indicates that Terraform detected no changes required at that checkpoint.

A clean plan is an important verification milestone. It does not replace application-level connectivity testing.

## 15. Terraform and Git Safety

The repository excludes local Terraform state, plan files and sensitive backups.

Important ignored files include:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
crash.log
crash.*.log
imported-state-backup.json
```

Terraform state files may contain sensitive infrastructure information and must not be committed to a public repository.

The provider lock file should be committed to ensure consistent provider dependency selection.

## 16. Networking Verification and Testing

Infrastructure creation alone does not prove that network connectivity works.

A complete networking verification process must test both permitted and denied traffic.

### VPC and subnet verification

- Confirm the VPC CIDR.
- Confirm all four subnets.
- Confirm subnet Availability Zones.
- Confirm public IPv4 auto-assignment settings.
- Confirm DNS resolution and DNS hostnames.

### Routing verification

- Confirm the Internet Gateway is attached.
- Confirm the public route table has the local route.
- Confirm the public route table has the IGW default route.
- Confirm both public subnets use the public route table.
- Confirm private route tables have local routes.
- Confirm each private subnet uses its intended route table.

### Security Group verification

- Confirm only required inbound ports are allowed.
- Confirm the application accepts traffic from the ALB Security Group.
- Confirm the database accepts traffic from the application Security Group.
- Confirm unintended sources cannot access restricted ports.

### NACL verification

- Confirm public and private NACL associations.
- Confirm inbound and outbound rules.
- Confirm rule-number ordering.
- Confirm explicit deny behavior.
- Confirm ephemeral-port handling.
- Confirm return traffic is permitted where required.

### Connectivity testing

The next stage of this project should use actual workloads to test:

- EC2-to-EC2 communication.
- ALB-to-EC2 communication.
- Application-to-database communication.
- Allowed and denied port access.
- Security Group restrictions.
- NACL restrictions.
- Return traffic.
- Failure scenarios.

Record the test command, source, destination, port, expected result and actual result.

Do not mark a connectivity test as passed until it has been executed and verified.

## 17. Cost Management

This foundation was designed to avoid unnecessary AWS charges.

Important cost considerations:

- VPCs, subnets and route tables generally do not incur hourly charges.
- Internet Gateways do not have an hourly attachment charge.
- NAT Gateways can create significant hourly and data-processing charges.
- EC2, load balancers and RDS incur charges while provisioned or running, depending on the service.
- Avoid deploying unnecessary resources during networking-only exercises.

Always inspect Terraform plans before applying changes or destroying infrastructure.

## 18. Learning Outcomes

This project develops practical understanding of:

- AWS VPC architecture.
- IPv4 CIDR planning.
- Public and private subnet design.
- Multi-AZ networking.
- Internet Gateway routing.
- Route-table associations.
- Security Group stateful filtering.
- NACL stateless filtering.
- NACL rule evaluation.
- Ephemeral ports and return traffic.
- Network security boundaries.
- Terraform resource management.
- Importing manually created infrastructure.
- Terraform state and drift reconciliation.
- Infrastructure documentation and Git workflows.

## 19. Completion Criteria

The networking foundation should be considered complete when:

- [ ] VPC and subnet configuration is verified.
- [ ] DNS settings are verified.
- [ ] Internet Gateway attachment is verified.
- [ ] Route tables and associations are verified.
- [ ] Security Group rules are verified.
- [ ] Custom NACL rules and associations are verified.
- [ ] Inbound and outbound traffic behavior is tested.
- [ ] Return traffic and ephemeral ports are tested.
- [ ] Positive connectivity tests pass.
- [ ] Negative connectivity tests behave as expected.
- [ ] Terraform configuration matches the manually created infrastructure.
- [ ] Terraform state imports are verified.
- [ ] Terraform plan reports no unintended changes.
- [ ] Documentation and GitHub repository are updated.

---

**Project principle:** Build manually, understand the networking behavior, verify connectivity, document the results, then manage the infrastructure through Terraform.

Infrastructure should never be marked complete solely because AWS resources exist or Terraform configuration has been written.