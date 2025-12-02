# EKS-4: AWS EKS Cluster with Terraform

This repository contains Terraform code to deploy a production-ready Amazon EKS (Elastic Kubernetes Service) cluster with 4 worker nodes on AWS.

## Architecture

The infrastructure includes:

- **VPC** with public and private subnets across 3 availability zones
- **Internet Gateway** for public internet access
- **NAT Gateways** (one per AZ) for private subnet outbound traffic
- **EKS Cluster** with control plane logging enabled
- **EKS Node Group** with 4 worker nodes (configurable)
- **IAM Roles** for EKS cluster and worker nodes
- **OIDC Provider** for IAM Roles for Service Accounts (IRSA)
- **Security Groups** for cluster and node communication

## Prerequisites

- [Terraform](https://www.terraform.io/downloads.html) >= 1.0
- [AWS CLI](https://aws.amazon.com/cli/) configured with appropriate credentials
- [kubectl](https://kubernetes.io/docs/tasks/tools/) for cluster interaction

## AWS Account Setup

Before deploying, ensure your AWS account has:

1. **IAM User/Role** with permissions to create:
   - VPC resources (VPC, Subnets, Route Tables, NAT Gateways, Internet Gateways)
   - EKS clusters and node groups
   - IAM roles and policies
   - EC2 instances and security groups

2. **Service Quotas** sufficient for:
   - At least 4 EC2 instances of chosen type
   - Elastic IPs (3 for NAT gateways)
   - VPC limits

## Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/kelleyblackmore/EKS-4.git
   cd EKS-4
   ```

2. **Configure variables**
   ```bash
   cp terraform.tfvars.example terraform.tfvars
   # Edit terraform.tfvars with your desired values
   ```

3. **Initialize Terraform**
   ```bash
   terraform init
   ```

4. **Review the plan**
   ```bash
   terraform plan
   ```

5. **Apply the configuration**
   ```bash
   terraform apply
   ```

6. **Configure kubectl**
   ```bash
   aws eks update-kubeconfig --region <region> --name <cluster-name>
   ```

## Configuration Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `aws_region` | AWS region for deployment | `us-east-1` |
| `environment` | Environment name | `dev` |
| `project_name` | Project name for tagging | `eks-cluster` |
| `cluster_name` | EKS cluster name | `eks-cluster` |
| `cluster_version` | Kubernetes version | `1.28` |
| `vpc_cidr` | VPC CIDR block | `10.0.0.0/16` |
| `node_instance_type` | EC2 instance type for nodes | `t3.medium` |
| `node_desired_size` | Desired number of nodes | `4` |
| `node_min_size` | Minimum number of nodes | `4` |
| `node_max_size` | Maximum number of nodes | `6` |
| `node_disk_size` | Node disk size in GB | `50` |

## Outputs

After successful deployment, the following outputs are available:

- `cluster_name` - Name of the EKS cluster
- `cluster_endpoint` - EKS API server endpoint
- `configure_kubectl` - Command to configure kubectl
- `vpc_id` - VPC ID
- `private_subnet_ids` - Private subnet IDs
- `public_subnet_ids` - Public subnet IDs

## Cost Considerations

This deployment creates resources that incur costs:

- EKS cluster control plane (~$0.10/hour)
- 4 x t3.medium instances (~$0.0416/hour each)
- 3 x NAT Gateways (~$0.045/hour each + data transfer)
- Elastic IPs (free when attached to NAT Gateways)
- EBS volumes for nodes

Estimated monthly cost: ~$300-400 USD (varies by region and usage)

## Clean Up

To destroy all resources:

```bash
terraform destroy
```

## Security Notes

- The cluster API endpoint is publicly accessible by default. For production, consider:
  - Restricting access to specific CIDR blocks
  - Using VPN or AWS PrivateLink
- Node groups are deployed in private subnets
- Control plane logging is enabled for audit and security monitoring

## License

This project is licensed under the MIT License.