# Step-by-Step Walkthrough: AWS VPC Monitoring with Flow Logs & Logs Insights

This walkthrough documents creating two non-overlapping VPCs, launching EC2 instances, configuring IAM roles and VPC Flow Logs to stream network telemetry into Amazon CloudWatch, troubleshooting private cross-VPC routing via VPC Peering, and querying traffic logs with CloudWatch Logs Insights.

---

## Step 1: Set Up Two Non-Overlapping VPCs (`VPC and more`)

1. Sign in to the AWS Management Console with your IAM Admin user, navigate to **VPC → Your VPCs**, and click **Create VPC**.
2. Choose **VPC and more** and configure **VPC 1**:
   - **Name tag auto-generation:** `NetworkProjectSevenVPC-1`
   - **IPv4 CIDR block:** `10.1.0.0/16`
   - **Availability Zones (AZs):** `1` | **Public subnets:** `1` | **Private subnets:** `0`
   - **NAT gateways ($):** `None` | **VPC endpoints:** `None`
   - Click **Create VPC**.

![Create VPC 1 Settings](images/CreateVPC.png)

![Create VPC 1 Bottom Options](images/CreateVPC2.png)

![VPC 1 Created](images/OurFirstVPC.png)

3. Create **VPC 2** using **VPC and more** with a unique, non-overlapping CIDR block (**`10.2.0.0/16`**) and identical single-public-subnet settings.

![VPC 2 Created](images/OurSecondVPC.png)

![Both VPCs Available](images/MyTwoVPCs.png)

---

## Step 2: Launch EC2 Instances in Both VPCs

1. Navigate to **EC2 → Instances → Launch instances** and create **`ProjectSevenInstance-ForVPC-1`**:
   - **AMI:** `Amazon Linux 2023 AMI` | **Instance type:** `t3.micro`
   - **Key pair:** `Proceed without a key pair`
   - **Network settings:** VPC `NetworkProjectSevenVPC-1-vpc`, public subnet, **Auto-assign public IP:** `Enable`.
   - **Security group (`ProjectSevenSecGroup-1`):** Allow **SSH (`TCP 22`)** and **All ICMP - IPv4** from `0.0.0.0/0`.

![Launch Instance 1](images/LaunchFirstInstance.png)

![Instance 1 Network and Security Group](images/LaunchFirstInstance2.png)

2. Launch **`ProjectSevenInstance-ForVPC-2`** inside `NetworkProjectSevenVPC-2-vpc` with **Auto-assign public IP** enabled and inbound ICMP allowed.

![Both EC2 Instances Running](images/TwoCreatedInstances.png)

---

## Step 3: Create a CloudWatch Log Group & Initiate VPC Flow Logs

![Step 3 Flow Logs Architecture](images/FlowLogs.png)

1. Open **CloudWatch → Logs → Log Management → Create log group** in the same AWS region (`eu-central-1`), name it **`PrprojectSevenVPCFlowLogGroup`**, and click **Create**.

![CloudWatch Console Log Management](images/CloudWatchConsole.png)

![CloudWatch Console Overview](images/CloudWatchConsole2.png)

![Create CloudWatch Log Group](images/CreateLogGroup.png)

![Created Log Group](images/myLogGroup.png)

2. Open **VPC → Your VPCs**, select **`NetworkProjectSevenVPC-1-vpc`**, open the **Flow logs** tab, and click **Create flow log**.

![VPC Flow Logs Tab](images/FlowLogsTab.png)

---

## Step 4: Create an IAM Policy & Role for VPC Flow Logs

Because VPC Flow Logs requires explicit IAM permissions to publish records into CloudWatch Logs, configure a least-privilege IAM policy and service role:

1. Open **IAM → Policies → Create policy → JSON**, paste the CloudWatch Logs write permissions (`logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`, `logs:DescribeLogGroups`, `logs:DescribeLogStreams`), and save it as **`ProjectSevenVPCFlowLogPolicy`**.

![IAM Policy JSON Editor](images/createPolicy.png)

![IAM Policy Permissions Breakdown](images/policyDetailsClarification.png)

![Policy Summary Details](images/policyDetails.png)

2. Open **IAM → Roles → Create role**, select **Custom trust policy**, and set the service principal to **`https://amazonaws.com`**.

![IAM Roles Console](images/RolesConsole.png)

![Custom Trust Policy](images/TrustedEntity.png)

3. Attach **`ProjectSevenVPCFlowLogPolicy`**, name the role **`ProjectSevenVPCFlowRoleLog`**, and click **Create role**.

![Attach Permissions Policy](images/addPermissions.png)

![Permissions Selected](images/permissions.png)

![Role Name Configuration](images/RoleName.png)

![Role Review and Create](images/RoleName2.png)

![IAM Role Created](images/CreatedRole.png)

4. Return to the **Create flow log** tab, set **Name** to `ProjectSevenVPCFlowLog`, **Filter** to `All`, **Maximum aggregation interval** to `1 minute`, **Destination** to `Send to CloudWatch Logs` (`PrprojectSevenVPCFlowLogGroup`), select **`ProjectSevenVPCFlowRoleLog`**, and click **Create flow log**.

![Configure VPC Flow Log](images/BackToCreateFlowLogPage.png)

![Select IAM Role for Flow Log](images/BackToCreateFlowLogPage2.png)

## ![VPC Flow Log Created](images/OurCreatedFlowLog.png)

## Step 5: Baseline Connectivity Diagnostics (Before VPC Peering)

1. Connect to **`ProjectSevenInstance-ForVPC-1`** (`10.1.10.217`) via **EC2 Instance Connect** and copy the Private IPv4 address (`10.2.12.82`) and Public IPv4 address (`18.195.245.71`) of **`ProjectSevenInstance-ForVPC-2`**.

![Connected to Instance 1](images/Instance1-connected.png)

![Instance 2 Private and Public IP](images/instance2-privateIP.png)

2. Running `ping 10.2.12.82` fails with **100% packet loss** because no private routing path exists between the two VPCs yet. However, pinging Instance 2's **Public IPv4 address** succeeds from both Instance 1 and a local Windows Command Prompt, proving Instance 2's Security Group accepts ICMP traffic.

![Private IP Ping Loss](images/pingTest.png)

![Public IP Ping Success from Instance 1](images/pingingPublicIP.png)

![Public IP Ping from Local Windows Terminal](images/pingingFromCompTerminal.png)

![Local Public IP Reachability](images/pingingPublicIPLocally.png)

---

## Step 6: Establish VPC Peering & Bidirectional Route Tables

![Step 6 VPC Peering Architecture](images/VPCPeeringCon.png)

1. Open **VPC → Peering connections → Create peering connection**, name it **`VPC 1 <> VPC 2`**, select **`NetworkProjectSevenVPC-1-vpc`** (`10.1.0.0/16`) as Requester and **`NetworkProjectSevenVPC-2-vpc`** (`10.2.0.0/16`) as Accepter, and click **Create peering connection**.

![Create Peering Connection](images/CreatingPeeringConnection.png)

2. Click **Actions → Accept request** and confirm **Accept request** until the status becomes **Active**.

![Accept Peering Request](images/acceptingRequest.png)

![Peering Connection Active](images/establishedPeeringCon.png)

![Peering Connection Summary](images/OurCreatedPeeringConnection.png)

3. Update both public route tables to route cross-VPC traffic over the peering connection (`pcx-0f32d743d9100164c`):
   - In **`NetworkProjectSevenVPC-1-rtb-public`**, add route `10.2.0.0/16` → `pcx-0f32d743d9100164c`.
   - In **`NetworkProjectSevenVPC-2-rtb-public`**, add route `10.1.0.0/16` → `pcx-0f32d743d9100164c`.

![Select VPC 1 Route Table](images/editingRouteTables.png)

![Edit VPC 1 Routes](images/editRoutes.png)

![VPC 1 Routes Updated](images/ourUpdatedRoutes.png)

![Edit VPC 2 Routes](images/editingRoutesForSecondVPC.png)

![VPC 2 Routes Updated](images/secondRouteTableUpdated.png)

4. Re-test private connectivity from `ProjectSevenInstance-ForVPC-1` (`ping 10.2.12.82` and `ping -c 5`)—replies succeed immediately (`~0.47 ms`), while pinging `10.2.12.82` from a local Windows terminal times out (`100% loss`), confirming private-only isolation.

![Private Cross-VPC Ping Replies](images/publicVPCPinging.png)

![Local Private IP Timeout](images/pingingLocallyPublicIP.png)

![Bounded 5-Packet Ping Test](images/ping-c5.png)

---

## Step 7: Analyze VPC Flow Logs in CloudWatch & Logs Insights

1. Open **CloudWatch → Logs → Log Management → `PrprojectSevenVPCFlowLogGroup`** and open the network interface log stream (`eni-0a13d962e58c0ac42-all`).

![CloudWatch Log Group](images/logGroup.png)

![ENI Log Stream](images/logStreams.png)

2. Inspect the captured flow log records—comparing **`ACCEPT OK`** entries (authorized SSH and peered ICMP traffic) against **`REJECT OK`** entries (blocked unauthorized probes).

![Flow Log Events Stream](images/logEvents.png)

![Annotated Flow Log Fields](images/flowlog-annotated.png)

![Accept vs Reject Flow Log Records](images/bottom.png)

3. Open **CloudWatch → Logs → Logs Insights**, select **`PrprojectSevenVPCFlowLogGroup`**, load the sample query **`Return the top 10 byte transfers by source and destination IP addresses`**, and click **Run query** to aggregate bandwidth consumption across IP pairs.

![Logs Insights Console](images/LogsInsights.png)

![Select Sample Flow Log Query](images/LogsInsightsQuery.png)

![Run Logs Insights Query](images/run.png)

![Top 10 Byte Transfers Results](images/resultRunningQuery.png)
