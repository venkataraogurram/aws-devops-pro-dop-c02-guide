---
title: "AWS Certified DevOps Engineer Professional (DOP-C02): Revision Guide"
---

# How to use this guide

This is a revision guide for people who have already completed a video course. It lists what each service is, and the facts the exam tends to test. Read one domain at a time, then attempt the mock exam.

Domain weights (check the official exam guide for the current numbers):

| Domain | Weight |
|---|---|
| 1. SDLC automation | 22% |
| 2. Configuration management and IaC | 17% |
| 3. Resilient cloud solutions | 15% |
| 4. Monitoring and logging | 15% |
| 5. Incident and event response | 14% |
| 6. Security and compliance | 17% |

**How to read the questions.** Almost every question is a scenario with a hidden constraint. Find the constraint first:

- "Least operational overhead" means a managed service, not custom code.
- "Most cost-effective" means the cheaper option that still meets the stated requirement.
- "Near real time" means Kinesis or a CloudWatch Logs subscription filter, not an S3 export.
- "Automatically" means EventBridge, Config remediation, or SSM Automation.
- "No downtime / fast rollback" means blue/green or immutable.
- "Across accounts / the whole organization" means Organizations, StackSets, SCPs, delegated administrators, or an organization trail.

---

# Domain 1: SDLC automation (22%)

## 1.1 CodeCommit and source control

- CodeCommit no longer accepts new customers (since July 2024). It can still appear in questions. Newer scenarios use GitHub, GitLab or Bitbucket through **CodeConnections** (formerly CodeStar Connections).
- CodeCommit triggers: EventBridge rules (preferred), or notifications to SNS or Lambda.
- Approval rule templates enforce the number of approvers on pull requests.
- Cross-account CodeCommit access needs an IAM role in the repository account that the other account assumes.
- Authentication is HTTPS with Git credentials or the credential helper, or SSH. It is not IAM access keys directly.

## 1.2 CodeBuild

- Fully managed build service. No servers to manage. You are billed per build minute.
- The build is described by `buildspec.yml` in the source root, or inline in the project.
- **Phases:** `install`, `pre_build`, `build`, `post_build`.
- **Sections:** `env` (variables, `parameter-store`, `secrets-manager`), `phases`, `artifacts`, `cache`, `reports`.
- Secrets: pull them from Parameter Store or Secrets Manager through the `env` section. Do not put plaintext secrets in the buildspec or in plaintext environment variables.
- **Cache:** S3 cache (shared between builds) and local cache (source, Docker layer, custom). It speeds up dependency-heavy builds.
- **VPC access:** to reach private resources (for example an RDS database in a private subnet), configure the project with a VPC, subnets and security groups. The build then needs a NAT gateway or VPC endpoints to reach the internet or AWS APIs.
- **Docker builds:** enable privileged mode to run the Docker daemon.
- **Reports:** test reports (JUnit, Cucumber and so on) and code coverage go to report groups.
- **Logs:** CloudWatch Logs or S3.
- **Batch builds** run several builds in one request.
- Build environments can be managed images, custom images from ECR, or reserved capacity fleets.
- The service role needs access to S3, CloudWatch Logs and anything the build touches (ECR, Parameter Store).

## 1.3 CodeDeploy

CodeDeploy deploys to EC2/on-premises, Lambda and ECS. It does not deploy to Elastic Beanstalk (Beanstalk has its own mechanism).

### EC2 / on-premises

- Requires the **CodeDeploy agent** on each instance. Instances need an instance profile with S3 read access to the artifacts.
- Targets are chosen by tags or Auto Scaling groups, set in the **deployment group**.
- **Deployment types:** in-place, and blue/green.
- **In-place** updates existing instances. Instances can be deregistered from the load balancer during the update. Deployment configurations: `OneAtATime`, `HalfAtATime`, `AllAtOnce`, or a custom minimum healthy hosts value.
- **Blue/green on EC2** creates a replacement Auto Scaling group (or uses tagged instances), then reroutes traffic at the load balancer. The original instances can be terminated or kept after a configurable wait.
- **appspec.yml** (EC2) sections: `version`, `os`, `files`, `permissions`, `hooks`.
- **Hook order (in-place):** ApplicationStop, DownloadBundle, BeforeInstall, Install, AfterInstall, ApplicationStart, ValidateService. For deployments with a load balancer, there are extra BeforeBlockTraffic / AfterBlockTraffic / BeforeAllowTraffic / AfterAllowTraffic hooks.
- Hook scripts must return exit code 0, or the lifecycle event fails. Each hook has a timeout.
- Logs on the instance: `/var/log/aws/codedeploy-agent/codedeploy-agent.log` and the deployment root under `/opt/codedeploy-agent/deployment-root/`.

### Lambda

- Always a blue/green style traffic shift between function versions, done through an alias.
- Configurations: **Canary** (for example Canary10Percent5Minutes), **Linear** (for example Linear10PercentEvery1Minute), and **AllAtOnce**.
- Hooks: `BeforeAllowTraffic` and `AfterAllowTraffic` (each a Lambda function that validates and reports back).
- With SAM, `AutoPublishAlias` and `DeploymentPreference` configure this automatically, including `Alarms` for rollback and `Hooks` for pre and post traffic functions.

### ECS

- Blue/green only, through CodeDeploy, using an ALB or NLB with two target groups (blue and green) and a test listener.
- Hooks: BeforeInstall, AfterInstall, AfterAllowTestTraffic, BeforeAllowTraffic, AfterAllowTraffic.
- Uses Canary, Linear or AllAtOnce traffic shifting.
- ECS has a separate native rolling update (the ECS deployment controller), controlled by `minimumHealthyPercent` and `maximumPercent`.

### Rollback

- Automatic rollback can trigger on a failed deployment or when a CloudWatch alarm fires.
- A rollback is itself a new deployment that redeploys the last known good revision. It is not a restore.
- If a rollback is needed because of a bad file left on the instance, note that CodeDeploy can be set to overwrite, retain or fail on existing files.

## 1.4 CodePipeline

- Orchestrates the release process. **Stages** contain **actions**. Action categories: Source, Build, Test, Deploy, Approval, Invoke.
- Actions in a stage run in the order of `runOrder`. The same number runs in parallel.
- Artifacts pass between actions through an S3 artifact store. They are encrypted with KMS.
- **Triggers:** EventBridge (CodeCommit, S3, ECR), CodeConnections (GitHub, Bitbucket, GitLab) or webhooks. Periodic polling is the legacy option.
- **Manual approval:** pauses the pipeline and can send an SNS notification. The approver needs `codepipeline:PutApprovalResult`.
- **Invoke actions:** Lambda (must call `PutJobSuccessResult` or `PutJobFailureResult`, or the action times out) and Step Functions.
- **Deploy providers:** CodeDeploy, CloudFormation, Elastic Beanstalk, ECS, S3, Service Catalog, OpsWorks and others.
- **CloudFormation actions:** CREATE_UPDATE, REPLACE_ON_FAILURE, DELETE_ONLY, CHANGE_SET_REPLACE, CHANGE_SET_EXECUTE.
- **Cross-account deployments (common scenario):**
    1. The artifact bucket policy allows the target account.
    2. The artifacts are encrypted with a **customer-managed KMS key** (the AWS-managed `aws/s3` key cannot be shared), with a key policy allowing the target account.
    3. The pipeline role assumes a role in the target account, and that role has access to the bucket and the key.
- **Cross-region:** one artifact bucket per region the pipeline deploys to.
- Pipeline types V1 and V2. V2 adds pipeline-level variables, triggers filtered by branch or tag, and execution modes (superseded, queued, parallel).
- Pipeline state changes are emitted to EventBridge, which is the way to notify on failures.
- Stage-level conditions and "retry stage" exist for failure handling.

## 1.5 CodeArtifact

- Managed artifact repository for npm, PyPI, Maven, NuGet, and others.
- **Domain** contains repositories. Domains allow deduplicated storage and cross-account sharing.
- **Upstream repositories** let one repository pull from another, or from public registries (npm, PyPI, Maven Central) through an external connection.
- Package version origin controls prevent dependency confusion attacks.
- Authentication: `aws codeartifact get-authorization-token` produces a token valid for up to 12 hours.

## 1.6 Deployment strategies

| Strategy | Downtime | Capacity during deploy | Rollback | Cost |
|---|---|---|---|---|
| All at once | Yes | Zero while updating | Redeploy | Lowest |
| Rolling | No | Reduced | Redeploy | Low |
| Rolling with additional batch | No | Full | Redeploy | Slightly higher |
| Immutable | No | Full | Terminate new instances | Higher |
| Blue/green | No | Full | Swap back | Highest (two fleets) |
| Canary | No | Full | Shift back | Depends |
| Linear | No | Full | Shift back | Depends |

Know how to implement blue/green with:

- Route 53 weighted records
- ALB weighted target groups
- Lambda aliases
- Beanstalk CNAME swap
- CodeDeploy for EC2, ECS and Lambda

## 1.7 Elastic Beanstalk

- PaaS for web apps. Handles provisioning, load balancing, scaling and monitoring.
- **Environment tiers:** web server, and worker (reads from an SQS queue).
- **Deployment policies:** all at once, rolling, rolling with additional batch, immutable, and traffic splitting (canary).
- **Blue/green:** clone the environment and swap CNAMEs (`eb swap`).
- **Customization:**
    - `.ebextensions/*.config` (YAML/JSON) for packages, files, commands, resources and option settings
    - `Procfile`
    - `.platform/` hooks and nginx config
    - `env.yaml`
- **Database:** do not create RDS inside the environment for production, because it is deleted with the environment. Create it separately and pass the connection string.
- Lifecycle policies manage application version retention.
- Managed platform updates apply minor and patch updates in a maintenance window.
- Enhanced health reporting gives colors (Green, Yellow, Red, Grey) and causes.
- Beanstalk can run Docker, including multi-container Docker using ECS.

## 1.8 Container build and deploy

### ECR

- Image scanning: basic (on push, using Clair-based scanning) or enhanced (Amazon Inspector, continuous).
- Lifecycle policies expire old images.
- Replication to other regions or accounts.
- Cross-account pull needs a repository policy and the pulling role needs ECR permissions.
- Tag immutability prevents tags being overwritten.
- Log in with `aws ecr get-login-password | docker login ...`.

### ECS

- Launch types: EC2 and Fargate. Capacity providers manage scaling of EC2 capacity.
- **Task role** is what the application uses. **Task execution role** is used by ECS to pull images and write logs.
- Services run tasks behind a load balancer. Rolling update by default.
- ECS Service Connect and service discovery (Cloud Map) provide service-to-service connectivity.

### EKS

- Managed Kubernetes control plane. Node groups can be managed, self-managed, or Fargate.
- IAM roles for service accounts (IRSA) or EKS Pod Identity give pods AWS permissions.
- Cluster access: access entries, or the legacy `aws-auth` ConfigMap.
- CI/CD usually runs `kubectl`, Helm or a GitOps controller (Argo CD, Flux) from a build step.

## 1.9 Testing in the pipeline

- Unit tests run in CodeBuild.
- Integration and load tests can run in a CodeBuild action, a Lambda invoke, or Step Functions.
- **CodeGuru Reviewer** for static code analysis, **CodeGuru Profiler** for runtime profiling.
- **Inspector** and ECR scanning for vulnerabilities.
- Test reports in CodeBuild show history of pass and fail.

## 1.10 Likely Domain 1 scenarios

1. Cross-account pipeline: customer-managed KMS key, bucket policy, cross-account role.
2. Fast rollback with no downtime: blue/green, or immutable for Beanstalk.
3. Build needs a private database: run CodeBuild in the VPC.
4. Gradual Lambda release with automatic rollback: SAM `DeploymentPreference`, alarms, hooks.
5. A human must approve production: manual approval action with SNS.
6. Run tests against the green environment before cutover: ECS `AfterAllowTestTraffic` hook, or Lambda `BeforeAllowTraffic`.
7. Secrets in the build: Secrets Manager or Parameter Store through `buildspec` `env`.

---

# Domain 2: Configuration management and infrastructure as code (17%)

## 2.1 CloudFormation

### Template anatomy

- **Sections:** `AWSTemplateFormatVersion`, `Description`, `Metadata`, `Parameters`, `Rules`, `Mappings`, `Conditions`, `Transform`, `Resources` (the only required section), `Outputs`.
- **Parameter types:** String, Number, List, CommaDelimitedList, AWS-specific types (for example `AWS::EC2::KeyPair::KeyName`), and SSM parameter types that resolve the latest value at deploy time.
- **Pseudo parameters:** `AWS::Region`, `AWS::AccountId`, `AWS::StackName`, `AWS::StackId`, `AWS::NoValue`, `AWS::Partition`.
- **Dynamic references:** `{{resolve:ssm:...}}`, `{{resolve:ssm-secure:...}}`, `{{resolve:secretsmanager:...}}`.

### Intrinsic functions

`Ref`, `Fn::GetAtt`, `Fn::Sub`, `Fn::Join`, `Fn::Select`, `Fn::Split`, `Fn::FindInMap`, `Fn::ImportValue`, `Fn::If`, `Fn::Equals`, `Fn::And`, `Fn::Or`, `Fn::Not`, `Fn::Base64`, `Fn::GetAZs`, `Fn::Cidr`, `Fn::Transform`.

### Safe change management

- **Change sets** preview the effect of an update before executing it. They show whether a resource will be modified, replaced or removed.
- **Stack policy** protects specific resources from updates. Once set, all updates are denied by default unless explicitly allowed. A policy cannot be removed, only changed.
- **DeletionPolicy:** `Delete` (default), `Retain`, `Snapshot` (for supported resources, for example RDS, EBS, ElastiCache). Use it to protect data on stack deletion.
- **UpdateReplacePolicy:** the same options for when a resource is replaced during an update.
- **Termination protection** blocks accidental stack deletion.
- **Rollback configuration:** CloudWatch alarms monitored during and after the update. If one fires, the update rolls back.
- **Drift detection** finds resources changed outside CloudFormation. It reports but does not fix.
- **Resource import** brings existing resources under CloudFormation management. Needs `DeletionPolicy` set.
- **Stack states to know:**
    - `ROLLBACK_COMPLETE`: creation failed and rolled back. The stack must be deleted, it cannot be updated.
    - `UPDATE_ROLLBACK_FAILED`: use "Continue update rollback", optionally skipping the resources that cannot roll back.
    - `DELETE_FAILED`: usually a non-empty S3 bucket or a resource still in use by something else.
- **Update behaviours:** no interruption, some interruption, replacement.

### Signaling and bootstrapping

- **cfn-init** reads the `AWS::CloudFormation::Init` metadata (packages, groups, users, sources, files, commands, services).
- **cfn-signal** reports success or failure back to CloudFormation.
- **CreationPolicy** (with `ResourceSignal` count and timeout) makes the stack wait for signals from an EC2 instance or Auto Scaling group.
- **WaitCondition** and WaitConditionHandle are the older, more general form.
- **cfn-hup** watches metadata for changes and reapplies cfn-init.
- **UpdatePolicy** for Auto Scaling groups: `AutoScalingRollingUpdate`, `AutoScalingReplacingUpdate`, `AutoScalingScheduledAction`.

### Custom resources

- Backed by Lambda or SNS. Used for anything CloudFormation does not support, or for lookups (for example the latest AMI).
- The function receives a request with `RequestType` (Create, Update, Delete) and a `ResponseURL`. It **must send a response** to the pre-signed S3 URL. If it does not (for example, the function crashes), the stack hangs until the timeout (default one hour).
- The `cfn-response` module helps in Node.js and Python inline functions.

### Multiple stacks

- **Cross-stack references:** export values with `Export` and consume with `Fn::ImportValue`. An exported value cannot be changed or deleted while another stack imports it.
- **Nested stacks:** `AWS::CloudFormation::Stack` resources. Good for reusing components. The parent updates children.
- **Choosing:** use cross-stack references for loosely coupled, independently lifecycle-managed stacks. Use nested stacks for tightly coupled components that always deploy together.
- **Modules** and **Registry** types allow reusable resource definitions. Hooks (CloudFormation Hooks) enforce rules before provisioning.

### StackSets

- Deploy one template to many accounts and regions.
- **Permission models:**
    - *Self-managed:* you create `AWSCloudFormationStackSetAdministrationRole` in the administrator account and `AWSCloudFormationStackSetExecutionRole` in each target account.
    - *Service-managed:* integrates with Organizations. Deploys to OUs, and can **auto-deploy to new accounts** that join the OU. Needs trusted access enabled.
- A **delegated administrator** account can manage service-managed StackSets so the management account is not used.
- Operation preferences: failure tolerance, maximum concurrent accounts, region order.
- StackSets can also run in stack instances that are detached (retain) when you delete a StackSet.

### SAM and CDK

- **SAM:** a CloudFormation transform (`AWS::Serverless-2016-10-31`). Resource types: `AWS::Serverless::Function`, `Api`, `HttpApi`, `SimpleTable`, `StateMachine`, `LayerVersion`, `Application`. Commands: `sam init`, `sam build`, `sam local invoke`, `sam deploy`, `sam sync` (accelerate).
- **CDK:** define infrastructure in TypeScript, Python, Java, C# or Go. Constructs are L1 (CFN resources), L2 (curated) and L3 (patterns). Commands: `cdk init`, `cdk synth`, `cdk diff`, `cdk deploy`, `cdk bootstrap` (creates the staging resources: an S3 bucket, ECR repo and roles). CDK Pipelines is a self-mutating pipeline construct.

## 2.2 AWS Systems Manager (SSM)

Know each capability and when it is the right answer.

- **Parameter Store:**
    - Standard vs advanced tier (size, count, parameter policies).
    - Types: String, StringList, SecureString (KMS).
    - Hierarchies (`/app/prod/db/password`).
    - Parameter policies enable expiration and notifications (advanced tier only).
    - Public parameters hold the latest AMI IDs.
- **Run Command:** run a command or document on many managed instances, with no SSH. Targets by tag, instance ID or resource group. Rate control and error thresholds.
- **Session Manager:** shell access without SSH keys, bastion hosts or open inbound ports. IAM-controlled. Session logs go to S3 or CloudWatch Logs. Port forwarding is supported.
- **Automation:** runbooks (documents) with steps for multi-step operational tasks. Can run across accounts and regions, with approval steps (`aws:approve`). Common for patching AMIs, remediation and creating golden images.
- **State Manager:** keeps instances in a defined state (associations). Re-applies on a schedule.
- **Patch Manager:** patch baselines (rules, approved and rejected lists, auto-approval delay), patch groups (by tag `Patch Group`), maintenance windows, and scan vs install operations. Compliance reports.
- **Maintenance Windows:** scheduled tasks (Run Command, Automation, Lambda, Step Functions).
- **Inventory:** collects metadata (software, files, network). Resource Data Sync sends it to S3 for Athena queries.
- **Distributor:** package and distribute software.
- **OpsCenter** (OpsItems), **Explorer**, **Incident Manager** (see Domain 5).
- **Hybrid activation** registers on-premises servers and VMs as managed instances (prefix `mi-`).
- **Requirements for a managed instance:** SSM Agent installed and running, an instance profile with `AmazonSSMManagedInstanceCore`, and network access to the SSM endpoints (internet, NAT, or VPC interface endpoints for `ssm`, `ssmmessages`, `ec2messages`).
- **Documents (SSM docs):** Command, Automation, Policy, Session types.

## 2.3 Other configuration and governance services

- **AWS Config:**
    - Records configuration history and evaluates it against rules.
    - Managed rules and custom rules (Lambda or Guard).
    - **Remediation actions** use SSM Automation documents. Can be automatic with retries.
    - **Conformance packs** deploy sets of rules and remediations.
    - **Aggregators** collect data across accounts and regions (including organization-wide).
    - Advanced queries run SQL over configuration data.
- **Service Catalog:** portfolios of approved products (CloudFormation or Terraform templates). Constraints (launch, notification, template). Lets users launch infrastructure without needing broad permissions, through a launch role.
- **Control Tower:** landing zone, Account Factory, guardrails (preventive using SCPs, detective using Config).
- **Organizations:** OUs, SCPs, tag policies, backup policies, and delegated administration of services.
- **AWS Resource Access Manager (RAM):** share resources (subnets, Transit Gateway, License Manager configs and others) across accounts or within an organization.
- **OpsWorks (legacy):** Chef and Puppet. Rarely tested now, but know it is managed Chef/Puppet and lifecycle events (Setup, Configure, Deploy, Undeploy, Shutdown).
- **AMI building:** EC2 Image Builder (pipelines, recipes, components, distribution across accounts and regions, automatic rebuilds when a parent image updates). Alternative: SSM Automation or Packer in CodeBuild.
- **Tagging:** tag policies, and resource groups. Tag-based automation is common.

## 2.4 Likely Domain 2 scenarios

1. A stack update caused an outage: use change sets and rollback alarms next time.
2. A stack is stuck in `UPDATE_ROLLBACK_FAILED`: continue update rollback, skipping failed resources.
3. Keep an RDS database when the stack is deleted: `DeletionPolicy: Snapshot` or `Retain`.
4. Deploy the same baseline into every account, including new ones: service-managed StackSets with auto-deployment.
5. EC2 instance must signal success before the stack continues: `CreationPolicy` plus `cfn-signal`.
6. Patch fleet on a schedule with compliance reports: Patch Manager baselines and maintenance windows.
7. No SSH or bastion, with an audit trail: Session Manager with logging.
8. Standardize provisioning for developers without giving broad IAM rights: Service Catalog.
9. Always use the latest AMI: SSM public parameter type in the template parameter, or Image Builder.

---

# Domain 3: Resilient cloud solutions (15%)

## 3.1 High availability and scaling

### Auto Scaling

- **Scaling policies:** target tracking (simplest), step, simple, scheduled, and predictive.
- **Cooldowns and warm-up** prevent flapping.
- **Health checks:** EC2 (default) and ELB. Enable ELB health checks so unhealthy application instances are replaced.
- **Lifecycle hooks:** pause instances in `Pending:Wait` or `Terminating:Wait` so you can run custom actions (install software, drain logs, back up data). Triggered through EventBridge, SNS or SQS. The instance continues when the hook completes (`complete-lifecycle-action`) or times out (default 1 hour, max 48 hours of heartbeat extension).
- **Instance refresh** rolls out a new launch template across the group gradually.
- **Warm pools** keep pre-initialized instances ready to cut launch time.
- **Termination policies:** default is balance across AZs, then oldest launch configuration/template, then closest to the next billing hour. Instance scale-in protection prevents termination.
- **Launch templates** replace launch configurations (which are deprecated).
- Mixed instances with Spot and On-Demand.
- Suspend processes (for example `AZRebalance`, `ReplaceUnhealthy`) to debug.

### Load balancing

- **ALB:** layer 7, host and path routing, weighted target groups, WebSockets, Lambda targets. Authentication through Cognito or OIDC.
- **NLB:** layer 4, static IPs, extreme performance, preserves source IP, PrivateLink.
- **GWLB:** inline third-party appliances.
- **Cross-zone load balancing:** on by default for ALB, off by default for NLB.
- **Connection draining / deregistration delay:** finishes in-flight requests before removing a target.
- **Health checks:** path, interval, thresholds.
- **Sticky sessions**, and slow start.

### DNS and global traffic

- **Route 53 routing:** simple, weighted, latency, failover, geolocation, geoproximity, multivalue answer, IP-based.
- **Health checks:** endpoint, calculated (combine other checks) and CloudWatch alarm based. Needed for failover routing.
- **Alias records:** free, work at the zone apex, and can use "evaluate target health".
- **Global Accelerator:** static anycast IPs and fast regional failover. Compared with Route 53, it does not depend on DNS TTLs.
- **CloudFront:** origin failover groups, caching, and Lambda@Edge / CloudFront Functions.

## 3.2 Data resilience

- **RDS:** Multi-AZ gives synchronous standby for high availability (not for read scaling). Read replicas are asynchronous, can be cross-region, and can be promoted. Automated backups give point-in-time restore. Snapshots can be copied across regions and accounts (encrypted snapshots need a shared KMS key). RDS Proxy pools connections and speeds failover.
- **Aurora:** storage replicated six ways across three AZs. Up to 15 replicas, and failover is fast. **Global Database** gives cross-region replication with low RPO. Aurora Serverless v2, backtrack (MySQL), and cloning.
- **DynamoDB:** on-demand and provisioned capacity with auto scaling, **global tables** (multi-region, multi-active), **PITR** (35 days), on-demand backups, DAX caching, and TTL.
- **S3:** versioning, cross-region and same-region replication (needs versioning on both buckets), Object Lock, MFA delete, lifecycle rules, and Multi-Region Access Points.
- **EBS:** snapshots (incremental), Data Lifecycle Manager for automation, and Fast Snapshot Restore.
- **EFS:** multi-AZ by default, with backups and cross-region replication.
- **ElastiCache:** Redis replication groups with Multi-AZ and automatic failover. Memcached has no replication.
- **AWS Backup:** central policy-based backup across services and accounts, cross-region and cross-account copy, **Vault Lock** for WORM, and organization-level backup policies.

## 3.3 Disaster recovery

| Strategy | RPO / RTO | Cost | Description |
|---|---|---|---|
| Backup and restore | Hours | Lowest | Backups copied to another region, rebuilt on demand. |
| Pilot light | Tens of minutes | Low | Core data replicated, minimal infrastructure kept ready but off or small. |
| Warm standby | Minutes | Medium | A scaled-down but running copy of the full stack. |
| Multi-site active/active | Near zero | Highest | Full capacity in two or more regions. |

Also know **AWS Elastic Disaster Recovery (DRS)** for server replication into AWS.

## 3.4 Serverless and containers

- **Lambda:** versions (immutable) and aliases (pointers), reserved concurrency (limits and guarantees), provisioned concurrency (removes cold starts), DLQ and destinations for failed async invocations, retries (async: 2 retries by default), and event source mapping behaviour (stream shards, SQS visibility timeout).
- **API Gateway:** stages, canary release deployments, throttling, caching, and usage plans.
- **Step Functions:** orchestration with retry, catch and error handling. Standard vs Express workflows.
- **SQS and SNS:** decoupling. SQS DLQs, visibility timeout, FIFO. SNS fan-out to SQS. Message filtering.
- **ECS and EKS** resilience: multi-AZ placement, health checks, and capacity providers.

## 3.5 Likely Domain 3 scenarios

1. Cross-region DR with low RPO for a relational database: Aurora Global Database (or RDS cross-region read replica).
2. Run a custom action before an instance terminates: Auto Scaling lifecycle hook.
3. Failover to another region automatically: Route 53 failover records with health checks (or Global Accelerator).
4. Protect backups from deletion, including by admins: AWS Backup Vault Lock, S3 Object Lock.
5. Multi-region active/active NoSQL: DynamoDB global tables.
6. Reduce cold-start latency: Lambda provisioned concurrency.
7. Cheapest DR with an hours-long recovery time: backup and restore.

---

# Domain 4: Monitoring and logging (15%)

## 4.1 Amazon CloudWatch

### Metrics

- **Resolution:** standard is 1 minute (detailed monitoring on EC2), high resolution is as low as 1 second for custom metrics. Basic EC2 monitoring is every 5 minutes.
- EC2 does **not** publish memory or disk-space metrics by default. Install the **CloudWatch agent** (also collects logs, and can use StatsD and collectd).
- Custom metrics through `PutMetricData`. Metric math, and namespaces and dimensions.
- Metric streams send metrics near-real-time to Firehose.

### Alarms

- States: OK, ALARM, INSUFFICIENT_DATA.
- Actions: SNS, Auto Scaling, EC2 actions (stop, terminate, reboot, recover), Systems Manager OpsItems, and Incident Manager.
- **Composite alarms** combine alarms with AND/OR/NOT to reduce noise.
- **Anomaly detection** uses a machine-learned band.
- The treat-missing-data setting matters (`missing`, `notBreaching`, `breaching`, `ignore`).
- **Cross-account alarms** need cross-account observability or a shared role.

### Logs

- Hierarchy: log groups, log streams. Retention is set per log group (default never expire).
- **Metric filters** turn matches into metrics, which can then alarm.
- **Subscription filters** stream to Kinesis Data Streams, Firehose or Lambda in near real time. A destination in another account lets you centralize logs. Up to two subscription filters per log group.
- **Export to S3** (`CreateExportTask`) is a batch operation and can take up to 12 hours, so it is not real time.
- **Logs Insights** queries logs interactively with a purpose-built query language.
- **Live Tail** for real-time viewing. **Data protection policies** mask sensitive data.
- Encrypt log groups with KMS.
- Log classes: Standard and Infrequent Access.

### Other CloudWatch features

- **Synthetics** canaries: scripted checks of endpoints and workflows.
- **Container Insights** (ECS, EKS), **Lambda Insights**, **Application Insights**, **Contributor Insights** (top-N analysis), **ServiceLens** (with X-Ray), **RUM**, **Evidently**.
- **Embedded Metric Format (EMF):** emit metrics inside structured logs.
- **Dashboards** can span regions and accounts.
- **Cross-account, cross-region observability** with a monitoring account and source accounts through the Observability Access Manager.
- **Unified CloudWatch agent configuration** can be stored in Parameter Store and distributed with Run Command.

## 4.2 AWS X-Ray

- Distributed tracing across services. Shows service map, traces, latency and errors.
- **Instrumentation:** the X-Ray SDK or OpenTelemetry (ADOT) in code, plus the **X-Ray daemon** (or the CloudWatch agent) to relay data. On Lambda, enable active tracing. On Beanstalk, enable it through the console or `.ebextensions`. On ECS, run the daemon as a sidecar.
- **Segments and subsegments.** **Annotations** are indexed key-value pairs used for filtering. **Metadata** is not indexed.
- **Sampling rules** control the volume of traces recorded. The default is the first request each second plus 5% of additional requests.
- The instance or task role needs permission to write traces (`AWSXRayDaemonWriteAccess`).

## 4.3 Amazon EventBridge

- Event bus for AWS service events, custom events and SaaS partner events.
- **Rules** match event patterns or run on a schedule (cron or rate), and route to targets (Lambda, SQS, SNS, Step Functions, SSM Automation, CodePipeline, Kinesis, API destinations and more).
- **Cross-account and cross-region** event buses forward events, and the receiving bus needs a resource policy.
- **Archive and replay**, **schema registry**, **Pipes**, and **Scheduler**.
- Dead-letter queues for failed target deliveries, and retry policy.
- This is the usual trigger for pipelines, remediation, and notifications.

## 4.4 AWS CloudTrail

- Records API activity (who, what, when, from where).
- **Event types:** management events (default on), data events (S3 object level, Lambda invoke, DynamoDB item level and others; must be enabled, extra cost), and **Insights events** (unusual API activity).
- Event history in the console keeps 90 days of management events. For longer retention, create a **trail** that delivers to S3 (and optionally CloudWatch Logs).
- **Organization trail:** logs all accounts in the organization from the management account (or a delegated administrator).
- **Log file integrity validation** uses digest files with SHA-256 hashing and signing.
- **CloudTrail Lake:** managed event data store with SQL queries.
- Multi-region trail captures all regions. Global service events go to the home region unless a multi-region trail is used.
- Pair with EventBridge or CloudWatch metric filters to alert on specific API calls (for example root account use, security group changes).

## 4.5 Log aggregation and analytics

- **Kinesis Data Streams:** real-time, ordered per shard, custom consumers, replay within retention.
- **Kinesis Data Firehose:** managed delivery to S3, Redshift, OpenSearch, Splunk and HTTP endpoints. Can transform with Lambda and convert format. Near real time (buffering).
- **Amazon OpenSearch Service** for search and dashboards.
- **Athena** queries logs in S3 (CloudTrail, ALB, VPC Flow Logs, CloudFront, S3 access logs). Partitioning and columnar formats cut cost.
- **Managed Grafana and Managed Service for Prometheus** for container and open-source based monitoring.
- **VPC Flow Logs** go to CloudWatch Logs, S3 or Firehose. They record accepted and rejected traffic metadata, not content.
- **ELB access logs** go to S3. **S3 server access logs** go to another bucket. **CloudFront logs** go to S3.
- **Common central logging design:** each account streams logs through a subscription filter to a destination in a log archive account, then to Firehose and S3, with Athena or OpenSearch on top.

## 4.6 Likely Domain 4 scenarios

1. Memory metrics for EC2: CloudWatch agent.
2. Alert when an application logs "ERROR": metric filter and alarm.
3. Centralize logs from many accounts in near real time: subscription filters to a cross-account destination, Kinesis and Firehose.
4. Find which service in a call chain is slow: X-Ray service map.
5. Detect who deleted a resource: CloudTrail (with Athena or Lake for queries).
6. Alert on root user sign-in: CloudTrail with EventBridge or metric filter.
7. Reduce alarm noise from related alarms: composite alarms.
8. Detect unusual API call volume: CloudTrail Insights.

---

# Domain 5: Incident and event response (14%)

## 5.1 Event-driven automation

- **EventBridge + Lambda or SSM Automation** is the standard auto-remediation pattern.
- **Config rule + remediation action** (SSM Automation document) fixes non-compliant resources (for example, closing a public security group or enabling S3 encryption).
- **GuardDuty and Security Hub findings** go to EventBridge, then to Lambda, SNS, or Automation.
- **Auto Scaling and ELB health checks** replace unhealthy instances without human action.
- **EC2 auto recovery:** a CloudWatch alarm on `StatusCheckFailed_System` with the recover action keeps the instance ID, IP and metadata.
- **SNS** for notifications and fan-out, **SQS** for buffering and decoupling, **Step Functions** for multi-step workflows with retries.
- **AWS Chatbot** posts notifications to Slack or Chime and can run commands.

## 5.2 AWS Health

- **AWS Health Dashboard** shows service events and account-specific events (scheduled maintenance, retirements).
- Health events go to EventBridge (for example, to automatically handle EC2 retirement or alert the team).
- **Organizational view** aggregates Health events across accounts (needs Organizations and a Business, Enterprise On-Ramp or Enterprise support plan for the Health API).

## 5.3 Systems Manager Incident Manager

- **Response plans:** define who is engaged, escalation plans, runbooks and chat channels.
- **Contacts and escalation plans:** on-call engagement.
- Alarms (CloudWatch) and EventBridge events can start incidents.
- Post-incident analysis, with metrics and timelines.

## 5.4 Troubleshooting by service

- **CodeDeploy failures:** agent not running or outdated, instance profile lacks S3 access, hook script non-zero exit code, wrong `appspec.yml` path, a hook timeout, or an instance not tagged for the deployment group.
- **CodeBuild failures:** buildspec errors, missing VPC egress (NAT or endpoints), insufficient service role permissions, a Docker build without privileged mode.
- **CodePipeline failures:** a missing artifact or KMS permission in cross-account setups, a Lambda invoke that never reports back, an approval that nobody acts on.
- **CloudFormation failures:** insufficient IAM permissions, resource limit reached, invalid properties, circular dependency, custom resource that never responded, or a `cfn-signal` that never arrived (check `/var/log/cfn-init.log`, `/var/log/cfn-init-cmd.log`, `/var/log/cloud-init-output.log`).
- **Elastic Beanstalk failures:** check events, `eb logs`, and enhanced health. Request logs from the console or pull the last 100 lines.
- **Auto Scaling failures:** a launch template error (missing AMI, key pair, security group, or insufficient capacity), a lifecycle hook that is never completed, or an unhealthy-instance replacement loop caused by a bad health check.
- **ECS failures:** a task that cannot pull its image (the execution role or network path to ECR), insufficient resources, or failing health checks.
- **Lambda failures:** timeouts, memory, permissions, throttling (concurrency), and VPC networking without NAT.
- **SSM failures:** a managed instance not showing up (agent, instance profile, or network endpoints).

## 5.5 Incident response and forensics

- Isolate a compromised EC2 instance: swap its security group for one with no rules, snapshot the EBS volumes, preserve memory if needed, and do the analysis on a separate instance in an isolated environment.
- **Detective** investigates findings through graph analysis of logs.
- **GuardDuty** detects threats using CloudTrail, VPC Flow Logs and DNS logs, and other data sources (S3, EKS, RDS, Lambda, malware protection).
- Revoke IAM credentials: attach a deny-all policy or use a session revocation (for role sessions, a policy that denies tokens issued before a time).
- Remove exposed access keys immediately and rotate.

## 5.6 Likely Domain 5 scenarios

1. Automatically fix a noncompliant resource: Config rule and SSM Automation remediation.
2. Automatically react when an instance is scheduled for retirement: Health events through EventBridge.
3. Coordinate on-call response with runbooks: Incident Manager.
4. Alarm triggers a stop or recover of an instance: CloudWatch alarm EC2 actions.
5. A deployment is failing on only some instances: check agent, instance profile and hook logs on those instances.
6. Notify a chat channel about pipeline failures: EventBridge rule, SNS, and Chatbot.

---

# Domain 6: Security and compliance (17%)

## 6.1 Identity and access management

- **Policy evaluation:** an explicit deny always wins. Otherwise, access needs an explicit allow. With SCPs and permission boundaries, an action must be allowed by every applicable layer (SCP, boundary, identity or resource policy, session policy).
- **Roles and STS:** `AssumeRole` for cross-account and service access. Temporary credentials. External ID protects against the confused deputy problem for third parties.
- **Resource-based policies** can grant cross-account access directly (S3, KMS, SQS, Lambda, ECR). With a resource-based policy, the caller can keep its own permissions.
- **Permission boundaries** cap the maximum permissions of a user or role. They are used to delegate role creation safely.
- **SCPs** limit what accounts in an organization can do. They do not grant permissions and do not affect the management account.
- **IAM Identity Center** gives SSO across accounts with permission sets, federated with an external identity provider.
- **Federation:** SAML 2.0, OIDC (for example GitHub Actions to AWS), and Cognito for application users.
- **Instance profiles** give EC2 a role. Never put long-lived keys on instances.
- **IAM Access Analyzer** finds resources shared externally and validates policies. It can generate least-privilege policies from CloudTrail activity.
- **Credential report** and **access advisor** (last accessed) help clean up.
- **Service-linked roles** are predefined for services.
- **Conditions** to know: `aws:SourceIp`, `aws:PrincipalOrgID`, `aws:RequestedRegion`, `aws:MultiFactorAuthPresent`, `aws:SecureTransport`, `aws:SourceVpce`.

## 6.2 Secrets and encryption

### Secrets Manager vs Parameter Store

| | Secrets Manager | Parameter Store |
|---|---|---|
| Rotation | Built in (Lambda), native for RDS, Redshift, DocumentDB | None built in |
| Cost | Per secret per month plus API calls | Standard tier free |
| Cross-account | Resource policy | Advanced tier sharing is limited, use RAM for advanced parameters |
| Multi-region replication | Yes | No |
| Best for | Database credentials and rotating secrets | Configuration and simple secrets |

### KMS

- **Key types:** AWS-owned, AWS-managed (`aws/service`), customer-managed. Symmetric and asymmetric. Multi-Region keys.
- **Key policy** is the primary access control for a KMS key. IAM policies work only if the key policy allows it (through the default "enable IAM policies" statement).
- **Cross-account use** needs both the key policy (allow the external account or principal) and an IAM policy in the other account.
- **Grants** give temporary programmatic delegation.
- **Envelope encryption:** data keys encrypt the data, the KMS key encrypts the data key. KMS direct encryption is limited to 4 KB.
- **Automatic key rotation** (yearly) for symmetric customer-managed keys. Manual rotation for imported or asymmetric keys.
- **Deleting a key** has a mandatory waiting period of 7 to 30 days. Disable first.
- **Encrypted snapshot sharing** requires a customer-managed key shared with the target account (the AWS-managed key cannot be shared).
- **Encrypting an existing unencrypted resource** is done by copying (snapshot copy with encryption, then restore).
- **CloudHSM** for dedicated hardware modules when you need full control and FIPS 140-2 Level 3.
- **ACM** provisions and renews public TLS certificates for ELB, CloudFront and API Gateway. **ACM Private CA** issues private certificates.

## 6.3 Governance and detective controls

- **AWS Organizations** with SCPs, tag policies, backup policies, and delegated administrators.
- **Control Tower** guardrails (preventive SCPs, detective Config rules).
- **AWS Config** with conformance packs, aggregators, and remediation.
- **Security Hub** aggregates findings from GuardDuty, Inspector, Macie, Config, IAM Access Analyzer and others, and checks against standards (CIS, PCI DSS, AWS Foundational Security Best Practices). Central configuration through a delegated administrator.
- **GuardDuty:** threat detection.
- **Inspector:** vulnerability scanning for EC2, ECR images and Lambda functions. Uses the SSM Agent for EC2.
- **Macie:** discovers sensitive data in S3.
- **Detective:** investigation.
- **Firewall Manager:** central management of WAF, Shield Advanced, security groups, Network Firewall and Route 53 Resolver DNS Firewall across the organization.
- **Audit Manager:** collects evidence for audits.
- **AWS Artifact:** compliance reports and agreements.
- **Trusted Advisor** checks (security, cost, performance, fault tolerance, limits). Full checks need Business or Enterprise support.

## 6.4 Network security

- **Security groups:** stateful, allow rules only, attach to ENIs. **NACLs:** stateless, allow and deny rules, per subnet, evaluated in number order.
- **VPC endpoints:** gateway endpoints (S3, DynamoDB, free, route table entries) and interface endpoints (PrivateLink, most other services, cost per hour). Endpoint policies and bucket policies using `aws:SourceVpce`.
- **PrivateLink** exposes a service privately without peering or internet access.
- **AWS WAF** (layer 7 rules on ALB, CloudFront, API Gateway, AppSync), **Shield** (Standard is automatic, Advanced adds protection and response team support), **Network Firewall**.
- **TLS** everywhere: enforce `aws:SecureTransport` in bucket policies, HTTPS listeners on ALB.
- **Bastion alternatives:** Session Manager or EC2 Instance Connect Endpoint.

## 6.5 Security in the delivery pipeline

- Give CodeBuild, CodePipeline and CodeDeploy roles least privilege, scoped per project.
- No secrets in source code, buildspec or environment variables in plaintext. Use Secrets Manager or Parameter Store.
- Scan dependencies and images (CodeArtifact, ECR scanning, Inspector, CodeGuru Security, third-party SAST).
- Sign artifacts and enforce signing: **AWS Signer** for Lambda code and container images.
- Enforce approvals for production.
- Prevent direct pushes to protected branches, require reviews.
- Use OIDC federation for external CI (for example GitHub Actions) instead of long-lived keys.
- Audit everything with CloudTrail.

## 6.6 Data protection

- **S3:** default encryption (SSE-S3 is now on by default), SSE-KMS, SSE-C, client-side encryption. Block Public Access (account and bucket level). Bucket policies enforcing encryption and TLS. Access Points. Object Lock. Presigned URLs.
- **EBS:** encryption by default per region, and the key used is set at the account level. Encrypted volumes encrypt snapshots, and data in transit between instance and volume.
- **RDS:** encryption chosen at creation. An unencrypted database is encrypted by snapshot, copy-with-encryption, restore.
- **DynamoDB:** encrypted at rest always (owned, AWS-managed or customer-managed key).

## 6.7 Likely Domain 6 scenarios

1. Prevent all accounts from using unapproved regions or disabling CloudTrail: SCPs.
2. Cross-account access to an encrypted S3 bucket: bucket policy plus KMS key policy plus IAM permissions.
3. Rotate database credentials automatically: Secrets Manager.
4. Detect and remediate a public S3 bucket: Config rule with auto-remediation, Block Public Access.
5. Give developers the ability to create roles but not exceed a limit: permission boundaries.
6. Find unintended external access to resources: IAM Access Analyzer.
7. Centralize and prioritize security findings across accounts: Security Hub with GuardDuty, Inspector, Macie.
8. Enforce WAF rules across all accounts: Firewall Manager.
9. Share an encrypted snapshot with another account: customer-managed KMS key shared with that account.

---

# Final week checklist

## Services you should be able to explain in one minute

CodePipeline, CodeBuild, CodeDeploy (EC2, Lambda, ECS), CodeArtifact, CloudFormation (including StackSets and custom resources), CDK, SAM, Systems Manager (Parameter Store, Run Command, Session Manager, Automation, Patch Manager, State Manager), Config, Service Catalog, Control Tower, Organizations, Elastic Beanstalk, ECS, EKS, ECR, Lambda, API Gateway, Auto Scaling, ELB, Route 53, RDS and Aurora, DynamoDB, S3, AWS Backup, CloudWatch (metrics, logs, alarms, Insights, Synthetics), X-Ray, EventBridge, CloudTrail, Kinesis, Athena, GuardDuty, Security Hub, Inspector, Macie, KMS, Secrets Manager, IAM and STS, WAF and Shield, Firewall Manager, Health, Incident Manager.

## Common distinctions to be able to draw from memory

- Rolling vs rolling with additional batch vs immutable vs blue/green.
- Immutable (new ASG inside one environment) vs blue/green (a second environment and swap).
- CloudFormation cross-stack references vs nested stacks.
- StackSets self-managed vs service-managed.
- Secrets Manager vs Parameter Store.
- Multi-AZ vs read replica (RDS).
- Kinesis Data Streams vs Firehose.
- CloudWatch Logs export to S3 (batch) vs subscription filter (near real time).
- Security group (stateful) vs NACL (stateless).
- SCP vs permission boundary vs IAM policy.
- Task role vs task execution role (ECS).
- Annotations vs metadata (X-Ray).
- Config (state and compliance) vs CloudTrail (API activity) vs CloudWatch (metrics and logs).
- GuardDuty (threat detection) vs Inspector (vulnerabilities) vs Macie (sensitive data) vs Detective (investigation).

## Exam-day tactics

1. Read the last sentence of the question first, to see what is asked and the constraint.
2. Remove options that fail a hard requirement (for example, an option that needs manual steps when the question says "automatically").
3. When two answers both work, pick the one that is more managed and needs less custom code.
4. Flag long questions and return to them. You have roughly 3 minutes per question on average (75 questions, 180 minutes).
5. Do not change answers without a concrete reason.

Good luck with the mock exam.
