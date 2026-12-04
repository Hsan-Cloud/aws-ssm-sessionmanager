### Install SessionManager Plugin on your laptop
```
https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-macos-overview.html
```
```
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac_arm64/session-manager-plugin.pkg" -o "session-manager-plugin.pkg"
```
```
sudo installer -pkg session-manager-plugin.pkg -target /

sudo ln -s /usr/local/sessionmanagerplugin/bin/session-manager-plugin /usr/local/bin/session-manager-plugin
```
```
rm -rf session-manager-plugin.pkg 
```

# SSM With VPC Endpoint

A Terraform demo project demonstrating how to access private Amazon EC2 instances using **AWS Systems Manager (SSM) Session Manager through Interface VPC Endpoints (AWS PrivateLink)**.

Unlike the NAT Gateway approach, this architecture allows private EC2 instances to communicate with AWS Systems Manager through private network connectivity without requiring an Internet Gateway or NAT Gateway.

## Architecture

```text
              Local Machine
                   |
                   | AWS CLI
                   v
           AWS Systems Manager
                   |
                   |
+-------------------------------------------+
|                  AWS VPC                 |
|                10.0.0.0/16                |
|                                           |
|  Private Subnets                          |
|                                           |
|  +-------------------+                    |
|  | Private EC2 #01   |                    |
|  | Ubuntu 24.04      |                    |
|  +-------------------+                    |
|                                           |
|  +-------------------+                    |
|  | Private EC2 #02   |                    |
|  | Ubuntu 24.04      |                    |
|  +-------------------+                    |
|                                           |
|  +-------------------+                    |
|  | Private EC2 #03   |                    |
|  | Ubuntu 24.04      |                    |
|  +-------------------+                    |
|                                           |
|  Interface VPC Endpoints                  |
|                                           |
|  +-------------------+                    |
|  | SSM Endpoint      |                    |
|  +-------------------+                    |
|                                           |
|  +-------------------+                    |
|  | SSM Messages      |                    |
|  +-------------------+                    |
|                                           |
|  +-------------------+                    |
|  | EC2 Messages      |                    |
|  +-------------------+                    |
|                                           |
|  PrivateLink                             |
+-------------------------------------------+
```

## AWS Resources

| Resource | Configuration |
|---|---|
| Region | ap-northeast-1 |
| VPC | 10.0.0.0/16 |
| Public Subnets | 3 (created, but no public routing) |
| Private Subnets | 3 |
| EC2 Instances | 3 |
| Instance Type | t2.micro |
| AMI | Ubuntu 24.04 LTS |
| IAM Policy | AmazonSSMManagedInstanceCore |
| NAT Gateway | Not Used |
| Internet Gateway | Not Used |
| Interface VPC Endpoints | 3 |

### VPC Endpoints

| Endpoint | AWS Service |
|---|---|
| SSM | `com.amazonaws.ap-northeast-1.ssm` |
| SSM Messages | `com.amazonaws.ap-northeast-1.ssmmessages` |
| EC2 Messages | `com.amazonaws.ap-northeast-1.ec2messages` |

## How It Works

1. Three EC2 instances are deployed in private subnets without public IP addresses.
2. An IAM Instance Profile provides the required permissions to the SSM Agent.
3. Three Interface VPC Endpoints are deployed in the private subnets.
4. Private DNS is enabled for the endpoints.
5. The SSM Agent communicates with AWS Systems Manager through AWS PrivateLink.
6. Administrators connect to private EC2 instances using Session Manager.

The instances do not require NAT Gateway or Internet Gateway connectivity for supported SSM communications.

## Prerequisites

- AWS Account
- AWS CLI
- Terraform >= 1.12
- AWS Provider >= 6.0.0
- Session Manager Plugin
- Appropriate AWS IAM permissions

Verify installations:

```bash
terraform version
aws --version
session-manager-plugin --version
```

Configure AWS credentials:

```bash
aws configure
```

## Deployment

**1. Initialize Terraform**

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply -auto-approve
```

## Connect to Private EC2 Instances


Connect to an instance:

```bash
aws ssm start-session --target <INSTANCE_ID>
```

### Terraform Outputs
```
Outputs:

instance_ids = {
  "instance01" = "i-Oaed55c03a9516e61"
  "instance02" = "i-Off74f6e8292072fa"
  "instance03" = "i-0104dd4c4b3d50215"
}
session_manager_commands = {
  "instance01" = "aws ssm start-session --target i-Oaed55c03a9516e61"
  "instance02" = "aws ssm start-session --target i-Off74f6e8292072fa"
  "instance03" = "aws ssm start-session --target i-0104dd4c4b3d50215"
}
```
![Instances](images/Instances.png)

```
session_manager_role_arn = "arn:aws:iam::xxxxxxxxxxxx:role/frontend-session-manager-role"
```
![Role](images/frontend-session-manager-role.png)

```
vpc_endpoints = {
  "ec2_messages" = "vpce-0840242105781ab97"
  "ssm" = "vpce-02da2edd53d05990f"
  "ssm_messages" = "vpce-074ee9f2d34701189"
}
```
![Endpoints](images/Endpoints.png)
![SSM Managed Instance Core](images/AmazonSSMManagedInstanceCore.png)

## To Connect to your private EC2 instances
### To connect to private instance 01
```
$ aws ssm start-session --target i-Oaed55c03a9516e61

Starting session with SessionId: master-admin-lkd9hi7rk4xku47u95alc4od36
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 02:80:94:4d:b5:01 brd ff:ff:ff:ff:ff:ff
    inet 10.0.253.33/24 metric 100 brd 10.0.253.255 scope global dynamic enX0
       valid_lft 2616sec preferred_lft 2616sec
    inet6 fe80::80:94ff:fe4d:b501/64 scope link 
       valid_lft forever preferred_lft forever
$ hostname
ip-10-0-253-25
```
### To connect to private instance 02
```
$ aws ssm start-session --target i-Off74f6e8292072fa

Starting session with SessionId: master-admin-4qvag3ecg9gnipxi6fenrzlcba
$ 
$ 
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 06:09:dc:b6:8b:27 brd ff:ff:ff:ff:ff:ff
    inet 10.0.254.221/24 metric 100 brd 10.0.254.255 scope global dynamic enX0
       valid_lft 2494sec preferred_lft 2494sec
    inet6 fe80::409:dcff:feb6:8b27/64 scope link 
       valid_lft forever preferred_lft forever
```

## Troubleshooting

Check SSM Agent status:

```bash
sudo systemctl status snap.amazon-ssm-agent
```

Check SSM Agent logs:

```bash
sudo journalctl -u snap.amazon-ssm-agent -f
```

Check DNS resolution:

```bash
nslookup ssm.ap-northeast-1.amazonaws.com
```

Check endpoint connectivity:

```bash
curl -I https://ssm.ap-northeast-1.amazonaws.com
```

Common issues:

- SSM Agent is not running.
- IAM Instance Profile is missing.
- VPC Endpoint is not available.
- VPC Endpoint security group does not allow inbound TCP 443.
- Private DNS is disabled.
- VPC DNS resolution or DNS hostnames are not enabled.
- Administrator lacks `ssm:StartSession` permission.

## Security Considerations

- EC2 instances are deployed in private subnets.
- No public IP addresses are assigned.
- No NAT Gateway or Internet Gateway is required for SSM communication.
- Endpoint security group allows HTTPS inbound traffic from the VPC CIDR.
- EC2 security group allows HTTPS outbound traffic to the endpoint security group.
- IAM uses `AmazonSSMManagedInstanceCore`.

For production, consider restricting endpoint security group access to the specific application subnets or EC2 security groups.

## Cleanup

Destroy all Terraform-managed resources after testing:

```bash
terraform destroy
```

## Key Learning Outcomes

- AWS Systems Manager Session Manager
- AWS PrivateLink
- Interface VPC Endpoints
- IAM Roles and Instance Profiles
- Private EC2 connectivity
- Private DNS
- Security Group references
- Terraform infrastructure provisioning
- NAT Gateway vs Interface VPC Endpoints

## References

- [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [VPC Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
- [AmazonSSMManagedInstanceCore](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonSSMManagedInstanceCore.html)

---
# aws-ssm-sessionmanager
