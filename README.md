# AWS Networking Project 7: VPC Monitoring with Flow Logs & CloudWatch Logs Insights

This repository documents an end-to-end **AWS Cloud Networking & Observability** implementation. Building upon a multi-VPC peering architecture (**`NetworkProjectSevenVPC-1`** and **`NetworkProjectSevenVPC-2`**), I configured **Amazon VPC Flow Logs** with least-privilege **AWS IAM** permissions to stream real-time IP traffic metadata into **Amazon CloudWatch Logs**, validated cross-VPC private connectivity (`ping`), and queried network traffic patterns using **CloudWatch Logs Insights**.

---

## Architecture Overview

### Baseline Peering Architecture (Project 6)

![Baseline VPC Peering Architecture](images/project6.png)

### Target VPC Flow Logs & CloudWatch Monitoring Architecture (Project 7)

![VPC Flow Logs and CloudWatch Architecture](images/projectPic.png)

### Core Components Built

- **Two Isolated VPCs (`eu-central-1` / Frankfurt):**
  - **`NetworkProjectSevenVPC-1` (`10.1.0.0/16`):** Provisioned with 1 public subnet (`10.1.0.0/20`), an Internet Gateway, a public route table, and a custom Security Group (`ProjectSevenSecGroup-1`) allowing SSH (`TCP 22`) and ICMP.
  - **`NetworkProjectSevenVPC-2` (`10.2.0.0/16`):** Provisioned with a non-overlapping IPv4 CIDR block, 1 public subnet, an Internet Gateway, a public route table, and a Security Group allowing ICMP traffic.
- **VPC Peering & Bidirectional Routing (`VPC 1 <> VPC 2`):**
  - Established an active VPC Peering Connection between Requester `NetworkProjectSevenVPC-1` and Accepter `NetworkProjectSevenVPC-2`, updating both public route tables (`10.2.0.0/16 -> pcx-...` and `10.1.0.0/16 -> pcx-...`).
- **IAM Permissions for VPC Flow Logs (`ProjectSevenVPCFlowLogPolicy` & `ProjectSevenVPCFlowRoleLog`):**
  - Created a customer-managed IAM policy granting `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`, `logs:DescribeLogGroups`, and `logs:DescribeLogStreams`, attached to an IAM role with a custom trust policy for `https://amazonaws.com`.
- **VPC Flow Logs & CloudWatch Logs Insights:**
  - Enabled **VPC Flow Logs** (`Filter: All`, `1 minute` aggregation interval) on `NetworkProjectSevenVPC-1` streaming to **`PrprojectSevenVPCFlowLogGroup`**.
  - Analyzed `ACCEPT OK` vs. `REJECT OK` flow records and executed **CloudWatch Logs Insights** queries to identify top byte transfers across source and destination IP addresses.

---

## Repository Contents

- **[`WALKTHROUGH.md`](WALKTHROUGH.md)** — Complete step-by-step build, IAM policy configuration, VPC peering troubleshooting, flow log analysis, and Logs Insights query guide with annotated screenshots.
- **`images/`** — Architecture diagrams and console screenshots covering every stage of the implementation.

---

## Challenges & Solutions

1. **Diagnosing Private vs. Public Reachability Before Peering Configuration:**
   - _Challenge:_ Pinging `ProjectSevenInstance-ForVPC-2`'s private IP (`10.2.12.82`) from `ProjectSevenInstance-ForVPC-1` resulted in 100% packet loss (`489 packets transmitted, 0 received`), even though pinging its public IP (`18.195.245.71`) succeeded from both EC2 and a local Windows terminal.
   - _Solution:_ Isolated the root cause to missing private inter-VPC routing—created and accepted the **VPC Peering Connection (`VPC 1 <> VPC 2`)** and added bidirectional routes in both VPCs' public route tables (`10.2.0.0/16` and `10.1.0.0/16` targeting `pcx-0f32d743d9100164c`).
2. **Granting VPC Flow Logs Write Access to CloudWatch Logs:**
   - _Challenge:_ By default, the VPC Flow Logs service lacks IAM permissions to create log streams and publish network flow records into a CloudWatch Log Group.
   - _Solution:_ Authored a custom IAM permissions policy (`ProjectSevenVPCFlowLogPolicy`) and custom trust policy (`Service: https://amazonaws.com`) bound to `ProjectSevenVPCFlowRoleLog`.
3. **Verifying Private-Only Isolation After Peering:**
   - _Challenge:_ Confirming that private IP traffic (`10.2.12.82`) traverses exclusively over the private VPC peering link rather than being exposed to the public internet.
   - _Solution:_ Tested `ping 10.2.12.82` from both `ProjectSevenInstance-ForVPC-1` (receiving sub-millisecond `0.47 ms` replies) and a local Windows Command Prompt (confirming `Request timed out` / 100% loss from external networks).
