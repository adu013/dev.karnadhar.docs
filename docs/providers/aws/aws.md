# AWS Provider (`aws`)

The standalone AWS provider plugin (`karnadhar-provider-aws`) reconciles 19 AWS infrastructure resource types and manages remote S3 state storage over `net/rpc`.

## Installation & Configuration

1. **Install the AWS plugin binary:**
   ```bash
   karnadhar plugin install aws
   ```

2. **Configure AWS credentials** in your shell (`aws configure`, `AWS_PROFILE`, or `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`).

3. **Set `provider: aws` in `config.yaml`:**
   ```yaml
   project: my-app
   environment: prod
   provider: aws
   region: ap-south-1
   backend: s3
   ```

## S3 Remote State & Distributed Locking

When `backend: s3` is active, the AWS plugin automatically provisions and hardens a regional state bucket (`karnadhar-state-<account>-<region>`) with AES-256 encryption, versioning, and blocked public access, and prevents concurrent applies using atomic `If-None-Match` lock writes.

## Networking & DNS Resources

* **`VPC`:** Virtual private clouds (`cidrBlock`, `enableDnsHostnames`, `enableDnsSupport`).
* **`Subnet`:** Public or private subnets (`vpcId`, `cidrBlock`, `availabilityZone`, `mapPublicIpOnLaunch`).
* **`InternetGateway`:** Internet gateways attached to a `VPC` (`vpcId`).
* **`RouteTable`:** Custom route tables with CIDR routes (`vpcId`, `routes`, `subnetIds`).
* **`SecurityGroup`:** Stateful ingress and egress firewall rules (`vpcId`, `description`, `ingress`, `egress`).
* **`LoadBalancer`:** Application Load Balancers (`subnets`, `securityGroups`, `scheme`).
* **`Listener`:** HTTP/HTTPS listeners forwarding traffic to target groups (`loadBalancerArn`, `port`, `protocol`, `defaultActions`).
* **`TargetGroup`:** Instance or IP target groups with health checks (`vpcId`, `port`, `protocol`, `targetType`, `healthCheckPath`).
* **`Route53HostedZone`:** Public or private VPC-associated DNS hosted zones (`name`, `privateZone`, `vpcId`).
* **`Route53Record`:** Alias, `A`, and `CNAME` DNS records (`zoneId`, `name`, `type`, `ttl`, `records`, `aliasTarget`).

## Compute, Containers & Serverless

* **`EC2Instance`:** Virtual machine instances (`imageId`, `instanceType`, `subnetId`, `securityGroupIds`, `keyName`, `iamInstanceProfile`, `userData`).
* **`ECSCluster`:** Amazon ECS clusters (`clusterName`, `containerInsights`).
* **`ECSService`:** Fargate services backed by task definitions and load balancers (`cluster`, `taskDefinition`, `desiredCount`, `subnets`, `securityGroups`, `targetGroupArn`).
* **`LambdaFunction`:** Serverless functions (`functionName`, `runtime`, `handler`, `role`, `s3Bucket`, `s3Key`, `memorySize`, `timeout`, `environment`).

## Security, Database, Storage & Hosting

* **`IAMRole`:** IAM execution and instance roles with trust policies (`assumeRolePolicy`, `managedPolicyArns`, `inlinePolicies`, `createInstanceProfile`).
* **`IAMPolicy`:** Customer-managed IAM policies (`policyDocument`, `description`).
* **`RDSInstance`:** Managed relational databases (`engine`, `engineVersion`, `instanceClass`, `allocatedStorage`, `dbName`, `masterUsername`, `masterUserPassword`, `vpcSecurityGroupIds`, `dbSubnetGroupName`). Syncs AWS `DeletionProtection` automatically when `lifecycle.preventDestroy: true` is set.
* **`S3Bucket`:** Object storage buckets (`bucket`, `acl`, `versioning`, `tags`).
* **`AmplifyApp`:** Frontend web hosting apps (`name`, `repository`, `oauthToken`, `environmentVariables`).

## Example: Protected Database & Web Tier

```yaml
kind: VPC
name: prod-vpc
spec:
  cidrBlock: 10.0.0.0/16
---
kind: Subnet
name: prod-subnet-a
spec:
  vpcId: "\${VPC.prod-vpc.id}"
  cidrBlock: 10.0.1.0/24
  availabilityZone: ap-south-1a
---
kind: RDSInstance
name: prod-postgres
lifecycle:
  preventDestroy: true
spec:
  engine: postgres
  instanceClass: db.t4g.micro
  allocatedStorage: 20
```
